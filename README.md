<p align="center">
  <img src="docs/assets/banner.svg" alt="ShopFlow Datagen" width="100%">
</p>

<p align="center">
  <a href="https://github.com/silvano-moraes-de-souza/shopflow-datagen/actions/workflows/ci.yml"><img src="https://github.com/silvano-moraes-de-souza/shopflow-datagen/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-2a78d6" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/license-MIT-52514e" alt="MIT">
  <a href="https://github.com/silvano-moraes-de-souza/30-days-data-eng"><img src="https://img.shields.io/badge/30%20dias-dia%2000-0b0b0b" alt="30 Dias de Dados e Engenharia de Software"></a>
</p>

> Dados sintéticos de e-commerce determinísticos, com um modo sujo que registra exatamente o que quebrou.

Todo projeto de [30 Dias de Dados e Engenharia de Software](https://github.com/silvano-moraes-de-souza/30-days-data-eng) lê deste gerador. A mesma seed produz os mesmos clientes, produtos, pedidos, itens e pagamentos em qualquer máquina, então um pipeline construído no dia 1 e um lakehouse construído no dia 4 trabalham sobre dados idênticos.

## Problema

Projetos de dados de portfólio costumam rodar sobre uma de duas coisas: um CSV pequeno do Kaggle que cabe na memória e nunca muda, ou linhas aleatórias sem estrutura. Nenhuma das duas permite testar o propósito de uma plataforma de dados. Não dá para medir cargas incrementais sem um dataset que cresce, não dá para medir um plano de consulta sobre 5.000 linhas, e não dá para avaliar uma ferramenta de qualidade de dados sem saber quantos problemas realmente existem nos dados.

## Solução

Um gerador que produz uma pequena loja brasileira de e-commerce em qualquer fator de escala:

| Tabela | Linhas na escala 1 | Observações |
|---|---:|---|
| customers | 20.000 | estado ponderado pela população, datas de cadastro espalhadas por 4 anos |
| products | 5.000 | 10 categorias, preços log-normais terminados em ,90, custo de 45 a 75% do preço |
| orders | 100.000 | curva de demanda com tendência, dia da semana, Black Friday, dezembro e Dia das Mães |
| order_items | ~169.000 | 1 a 12 itens por pedido, produtos mais baratos vendem mais |
| payments | 100.000 | pix, cartão (com parcelas), boleto, débito; status acompanha o status do pedido |

Com `--dirty`, ele também injeta nulos, linhas duplicadas, preços fora da curva, chaves estrangeiras órfãs e uma mudança de esquema, e grava a contagem exata de cada um em `_manifest.json`. Uma checagem de qualidade construída depois pode então ser avaliada: encontrou 175 das 175 linhas órfãs, ou não encontrou.

## Arquitetura

```mermaid
flowchart LR
    CFG[GenConfig<br/>seed, scale, window] --> C[customers]
    CFG --> P[products]
    C --> OC[order chunks<br/>500k orders each]
    P --> OC
    OC --> O[orders]
    OC --> I[order_items]
    OC --> PAY[payments]
    O & I --> D{dirty mode?}
    D -- yes --> INJ[Injector<br/>counts every change]
    D -- no --> W
    INJ --> W[writer]
    PAY --> W
    C --> W
    P --> W
    W --> F[(Parquet or CSV<br/>part files)]
    W --> M[_manifest.json<br/>rows, files, ground truth]
```

```mermaid
erDiagram
    customers ||--o{ orders : places
    orders ||--|{ order_items : contains
    products ||--o{ order_items : "sold as"
    orders ||--|| payments : "paid by"
    customers {
        bigint customer_id PK
        string full_name
        string email
        string state
        timestamp signup_at
    }
    products {
        bigint product_id PK
        string sku
        string category
        bigint price_cents
        bigint cost_cents
        bool active
    }
    orders {
        bigint order_id PK
        bigint customer_id FK
        timestamp ordered_at
        string status
        string channel
        bigint total_cents
        timestamp delivered_at
    }
    order_items {
        bigint order_item_id PK
        bigint order_id FK
        bigint product_id FK
        bigint quantity
        bigint line_total_cents
    }
    payments {
        bigint payment_id PK
        bigint order_id FK
        string method
        string status
        bigint amount_cents
        timestamp paid_at
    }
```

## Quickstart

```bash
uv sync
uv run shopflow-datagen --scale 1 --out data/sf1
uv run shopflow-datagen --scale 1 --out data/sf1-dirty --dirty
uv run pytest
```

Como dependência em outro projeto:

```bash
uv add "shopflow-datagen @ git+https://github.com/silvano-moraes-de-souza/shopflow-datagen"
```

```python
from pathlib import Path

from shopflow_datagen import DirtyConfig, GenConfig, generate_tables, write

# Arquivos no disco, mais um manifesto com contagens de linhas
manifest = write(GenConfig(scale=5, seed=42), out=Path("data/sf5"))

# Em memória, para testes: tabelas PyArrow e a verdade de referência do modo sujo
tables, ground_truth = generate_tables(GenConfig(scale=0.1, dirty=DirtyConfig.default_dirty()))
```

Saída da execução suja acima, impressa pela CLI:

```
customers          20,000 rows    1 files
products            5,000 rows    1 files
orders            100,505 rows    2 files
order_items       169,351 rows    1 files
payments          100,000 rows    1 files
total             394,856 rows  in 0.47s
  injected customers.email.null: 211
  injected orders.duplicate_rows: 505
  injected order_items.price_outlier: 160
  injected order_items.orphan_product_id: 175
  injected orders.schema_drift_rows: 20,101
  injected orders.channel.null: 788
  injected orders.sales_channel.null: 189
```

As contagens de nulos descrevem os arquivos como gravados: linhas duplicadas carregam seus nulos, e no arquivo com drift a coluna se chama `sales_channel`. Uma versão anterior contava os nulos antes da duplicação e da renomeação (975), o que o [data-quality-engine](https://github.com/silvano-moraes-de-souza/data-quality-engine) detectou ao encontrar 788 em `channel`.

## Resultados

Medido com [`bench/run.py`](bench/run.py): 1 aquecimento e 3 execuções cronometradas por caso, gravando Parquet com zstd no disco local. Máquina: laptop Intel Tiger Lake-H (6 núcleos / 12 threads), 23,8 GB de RAM, Windows 11, Python 3.11. Os números brutos estão em [`results/throughput_by_scale.json`](results/throughput_by_scale.json) e [`results/memory_by_chunk_size.json`](results/memory_by_chunk_size.json).

| Escala | Linhas gravadas | Tempo mediano | Mín / máx | Linhas por segundo | Pico de RSS | Tamanho em disco |
|---:|---:|---:|---:|---:|---:|---:|
| 0.1 | 40.867 | 0,05 s | 0,05 / 0,05 s | 777.474 | 96 MB | 0,7 MB |
| 1 | 394.351 | 0,89 s | 0,38 / 0,97 s | 441.523 | 173 MB | 6,4 MB |
| 10 | 3.915.163 | 4,06 s | 3,47 / 4,18 s | 964.682 | 496 MB | 51,5 MB |
| 50 | 19.531.906 | 23,74 s | 20,78 / 30,79 s | 822.849 | 575 MB | 261,8 MB |

![linhas por segundo por escala](docs/assets/throughput_by_scale_rows_per_s.png)

Da escala 10 para a 50 a contagem de linhas cresce 5x e o pico de memória cresce 16%, porque os pedidos são gerados e gravados um chunk por vez. A escala 1 teve grande variação entre execuções (0,38 a 0,97 s) em um laptop que também rodava outros processos. Os números foram mantidos como medidos.

O tamanho do chunk é o controle de memória. Na escala 10:

| Tamanho do chunk | Tempo mediano | Pico de RSS | Tamanho em disco |
|---:|---:|---:|---:|
| 100.000 | 4,13 s | 250 MB | 65,4 MB |
| 500.000 (padrão) | 4,16 s | 504 MB | 51,5 MB |
| 2.000.000 | 3,80 s | 646 MB | 49,9 MB |

![pico de memória por tamanho de chunk](docs/assets/memory_by_chunk_size_median_peak_rss_mb.png)

Chunks menores cortam a memória pela metade e usam 27% mais disco, porque zstd comprime pior arquivos Parquet pequenos. O tempo quase não muda.

### Os dados parecem uma loja?

De [`bench/profile_data.py`](bench/profile_data.py) na escala 1, salvo em [`results/data_profile.json`](results/data_profile.json):

| Métrica | Valor |
|---|---:|
| Ticket médio | R$ 360,23 |
| Mediana do valor do pedido | R$ 172,70 |
| Percentil 95 do valor do pedido | R$ 1.144,42 |
| Itens por pedido | 1,69 |
| Clientes com pelo menos um pedido | 70,4% |
| Participação dos pedidos do 1% de clientes com mais compras | 8,9% |
| Pedidos na Black Friday de 2025 | 536 |
| Mediana de pedidos por dia, de 1 a 23 de novembro de 2025 | 149 |
| Março de 2025 sobre março de 2024 | 1,31x |
| Entregues / cancelados / devolvidos / em trânsito | 88,6% / 6,0% / 3,8% / 1,6% |

![pedidos por mês](docs/assets/orders_by_month.png)

Essas formas foram ajustadas à mão, não ajustadas a dados reais de mercado. O objetivo são dados plausíveis o bastante para que uma consulta, um dashboard ou um detector de anomalias se comporte como se comportaria numa loja real.

## Como funciona

Clientes, produtos e pedidos são gerados com arrays NumPy e funções de compute do PyArrow. Não há loop de Python sobre as linhas.

Os timestamps dos pedidos vêm primeiro. Um dia é sorteado de uma curva de demanda (crescimento linear de 1,0 para 1,6 ao longo da janela, curva por dia da semana e multiplicadores para o fim de semana da Black Friday, Cyber Monday, de 1 a 20 de dezembro e a semana anterior ao Dia das Mães), depois uma hora de uma curva diária em horário de Brasília, que é convertida para UTC. O cliente é sorteado em seguida, apenas entre os que já tinham se cadastrado até aquele momento. Os clientes ficam ordenados por data de cadastro, então os elegíveis são sempre um prefixo desse pedido, e um `searchsorted` sobre a propensão cumulativa de compra escolhe um em O(log n) sem filtrar.

Os itens são sorteados por pedido a partir de uma distribuição de popularidade que favorece produtos mais baratos. Os subtotais são somados com `np.bincount`, e depois desconto e frete são aplicados (frete grátis a partir de R$ 199, caso contrário uma taxa fixa por região). Os pagamentos herdam o status do pedido: pedidos cancelados são recusados ou reembolsados, pedidos devolvidos são reembolsados, pedidos pendentes ficam sem pagamento.

Cada chunk de pedidos tem seu próprio stream aleatório a partir de `SeedSequence([seed, table, chunk])`, então um chunk não depende de quantos números aleatórios o anterior consumiu.

## Decisões de engenharia

| Decisão | Alternativas | Motivo |
|---|---|---|
| Dinheiro como centavos inteiros (`bigint`) | `float`, `decimal` | Floats não representam R$ 0,10 exatamente, e as somas desviam. Decimal é exato mas lento no NumPy e incômodo entre Parquet, Postgres e DuckDB. Inteiros são exatos em todos. |
| Timestamps gravados em UTC, curvas definidas em horário de Brasília | Timestamps locais | Todas as ferramentas a jusante concordam com UTC. O gerador converte uma vez, então "pico da noite" significa noite no Brasil. |
| NumPy + PyArrow, sem Faker | Faker, Mimesis | Faker gera linha por linha em Python, o que é lento demais para dezenas de milhões de linhas. Nomes e e-mails só precisam ser plausíveis, e pequenas listas de referência resolvem isso. |
| Geração em chunks com seeds por chunk | Gerar tudo de uma vez | A memória fica quase plana conforme a escala cresce, e os chunks poderiam rodar em paralelo depois sem mudar os resultados. |
| Sortear a hora do pedido primeiro, depois um cliente elegível | Sortear o cliente primeiro, depois uma hora após o cadastro | A primeira versão fazia o último, e o volume de pedidos cresceu 5x em dois anos em vez de seguir a tendência de 1,6x: cadastros tardios concentravam todos os pedidos nos últimos meses. `test_growth_follows_trend_not_signup_timing` impede que isso volte. |
| Modo sujo conta cada injeção | Injetar a uma taxa e relatar a taxa | Uma taxa diz aproximadamente quantos problemas existem. Uma contagem permite avaliar uma ferramenta de qualidade com exatidão. |
| Drift de esquema como part file separado | Esquema misto dentro de um arquivo | É assim que o drift aparece na prática: uma versão a montante muda o esquema e novos arquivos chegam com a nova forma ao lado dos antigos. |

## Trade-offs e limitações

A saída é determinística para uma dada seed, escala, janela de datas, tamanho de chunk e configuração suja. Mudar `chunk_size` muda os streams aleatórios, então as linhas diferem mesmo com a mesma seed.

A geração é single-threaded. Os chunks são independentes, então um pool de processos escalaria, mas a cerca de 800 mil linhas por segundo isso não foi o gargalo.

Popularidade de cliente e data de cadastro são independentes. Numa loja real, clientes mais antigos tendem a ter mais pedidos.

O modo sujo cobre nulos, duplicatas, outliers, chaves órfãs e uma mudança de esquema. Ele não produz erros de tipo (Parquet impõe tipos), dados que chegam atrasados ou atualizações em linhas existentes. Atualizações são o que o dia 3 (CDC) precisa, então serão adicionadas lá.

Ainda não há tabela de clickstream ou de eventos. O dia 17 (pedidos orientados a eventos) vai adicionar uma.

## Estrutura do projeto

```
src/shopflow_datagen/
  config.py        GenConfig, DirtyConfig, tamanhos de tabela por escala
  reference.py     estados, nomes, categorias, curvas
  generate.py      geradores de tabela vetorizados
  dirty.py         injetores com contagens exatas
  writer.py        part files Parquet/CSV e manifesto
  cli.py           comando shopflow-datagen
tests/             determinismo, integridade, invariantes de dinheiro, verdade de referência
bench/             scripts de benchmark e perfil dos dados
results/           JSON bruto do benchmark (versionado)
docs/assets/       gráficos gerados a partir de results/
```

## Próximos passos

- Atualizações e deletes ao longo do tempo, para CDC (dia 3)
- Um stream de eventos de pedidos, para o sistema orientado a eventos (dia 17)
- Anomalias de pagamento rotuladas, para o detector de anomalias (dia 23)
- Geração de chunks em paralelo

## Parte da série

Este é o dia 00 de [30 Dias de Dados e Engenharia de Software](https://github.com/silvano-moraes-de-souza/30-days-data-eng). Próximo: dia 01, E-commerce Data Pipeline.

## Autor

Silvano Moraes de Souza · [GitHub](https://github.com/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/)
