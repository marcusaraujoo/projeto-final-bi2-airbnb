# Airbnb NYC — Análise de Mercado, Operação e Precificação

Dashboard interativo desenvolvido no Power BI (formato `.pbip`) para análise exploratória e executiva da base de anúncios do Airbnb na cidade de Nova York (102 mil registros). O projeto cobre desde o tratamento e padronização de dados no Power Query até a modelagem dimensional em Star Schema, criação de indicadores em DAX e visualização analítica.

## Principais Insights

* **Concentração de Oferta e Receita:** Manhattan (43.558 anúncios) e Brooklyn (41.631 anúncios) concentram mais de 83% do inventário total e geram a maior parcela da receita potencial estimada de Nova York ($7,27 bi e $7,37 bi, respectivamente).
* **Taxa de Ocupação vs. Precificação:** Brooklyn apresenta a maior taxa de ocupação estimada entre os principais distritos (64,6%), superando Manhattan (61,2%) mesmo mantendo um preço médio competitivo ($625,10 contra $621,07).
* **Panorama Geral:** O mercado analisado opera com ticket médio de $623,84, taxa de ocupação média estimada de 61,5% e nota média de avaliação de 3,28.

## Arquitetura de Dados (Modelagem Star Schema)

Os dados brutos (`Staging_Airbnb`) foram normalizados no Power Query para eliminar redundâncias e garantir performance nas consultas DAX:

* **`fAnuncios` (Tabela Fato):** Métricas transacionais e quantitativas por anúncio (`price`, `service_fee`, `minimum_nights`, `number_of_reviews`, `review_rate_number`, `availability_365`, `lat`, `long`) conectadas às chaves estrangeiras das dimensões.
* **`dLocalizacao` (Dimensão):** Hierarquia geográfica padronizada por distrito (`neighbourhood_group`) e bairro (`neighbourhood`).
* **`dAnfitrioes` (Dimensão):** Perfil dos anfitriões (`host_id`, `host_name`, `host_identity_verified`).
* **`dPerfilImovel` (Dimensão):** Características operacionais da hospedagem (`room_type`, `cancellation_policy`, `instant_bookable`).
* **`dCalendario` (Dimensão):** Tabela calendário vinculada à data da última avaliação (`last_review`) para análises temporais.
* **`_Medidas` (Tabela de Medidas):** Repositório dedicado para organização das fórmulas DAX.

## Tratamento e Qualidade de Dados (ETL — Power Query)

* **Padronização Categórica:** Correção de inconsistências ortográficas na base original (como a unificação de `"Manhatan"` em `"Manhattan"`) e tratamento de valores nulos em campos de texto (`"Não Informado"`).
* **Reconstrução de Coordenadas Geográficas:** Restauração da precisão decimal das colunas `lat` e `long` utilizando manipulação de texto e conversão explícita com localidade `en-US` (`Number.FromText`), garantindo a plotagem exata nos cinco distritos de Nova York.
* **Tipagem e Integridade:** Conversão de campos monetários, datas e indicadores booleanos antes da carga no modelo analítico.

## Principais Medidas DAX

```dax
Total Anuncios = COUNTROWS(fAnuncios)

Preco Medio = AVERAGE(fAnuncios[price])

Taxa Ocupacao Estimada = 
DIVIDE(
    AVERAGE(fAnuncios[availability_365]),
    365,
    0
)

Receita Potencial Estimada = 
SUMX(
    fAnuncios,
    fAnuncios[price] * fAnuncios[availability_365]
)

Nota Media Avaliacao = AVERAGE(fAnuncios[review_rate_number])