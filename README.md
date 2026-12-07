# Análise de Mercado, Precificação e Operação — Airbnb NYC

Projeto de Business Intelligence desenvolvido no Power BI (formato `.pbip`) para análise exploratória e executiva da base de anúncios do Airbnb na cidade de Nova York, contemplando mais de 102 mil registros. A solução abrange o pipeline completo de engenharia e análise de dados: extração e saneamento via Power Query (M), modelagem dimensional em Star Schema, construção de métricas dinâmicas em DAX e visualização interativa orientada à tomada de decisão.

---

## Sumário

1. [Contexto e Objetivos de Negócio](#contexto-e-objetivos-de-negócio)
2. [Principais Insights](#principais-insights)
3. [Arquitetura e Modelagem de Dados (Star Schema)](#arquitetura-e-modelagem-de-dados-star-schema)
4. [Pipeline de ETL e Qualidade de Dados](#pipeline-de-etl-e-qualidade-de-dados)
5. [Dicionário de Medidas DAX](#dicionário-de-medidas-dax)
6. [Visão Geral das Páginas do Dashboard](#visão-geral-das-páginas-do-dashboard)
7. [Estrutura do Repositório](#estrutura-do-repositório)
8. [Tecnologias Utilizadas](#tecnologias-utilizadas)
9. [Como Executar o Projeto](#como-executar-o-projeto)

---

## Contexto e Objetivos de Negócio

O mercado de locação de curta temporada em Nova York apresenta alta heterogeneidade entre distritos, tipos de acomodação e perfis de anfitriões. Este projeto foi estruturado para responder a quatro perguntas principais:

* **Distribuição de Oferta e Receita:** Onde se concentra o maior volume de anúncios e qual o potencial financeiro estimado por distrito e bairro?
* **Dinâmica de Precificação e Ocupação:** Como o preço médio diário e a taxa de ocupação estimada variam conforme a localização e a categoria do imóvel?
* **Perfil Operacional dos Anfitriões:** Qual o impacto da verificação de identidade, da reserva instantânea e das políticas de cancelamento na operação?
* **Engajamento e Avaliação:** Quais segmentos concentram o maior volume de avaliações e melhores notas médias dos hóspedes?

---

## Principais Insights

* **Concentração Geográfica de Inventário e Receita:** Manhattan (43.558 anúncios) e Brooklyn (41.631 anúncios) concentram mais de 83% de toda a oferta ativa da plataforma em Nova York, liderando também o potencial de receita anual estimada ($7,27 bilhões e $7,37 bilhões, respectivamente).
* **Desempenho Operacional do Brooklyn:** Brooklyn registra a maior taxa de ocupação estimada entre os cinco distritos (64,6%), superando Manhattan (61,2%) mesmo operando com ticket médio ligeiramente superior ($625,10 contra $621,07).
* **Panorama Consolidado do Mercado:** O portfólio analisado totaliza 102.058 anúncios válidos, com diária média de $623,84, taxa de ocupação média estimada de 61,5%, nota média de avaliação de 3,28 e receita potencial acumulada de $17,17 bilhões.
* **Assimetria nos Distritos Periféricos:** Queens (13.197 anúncios) apresenta o maior preço médio entre os grandes distritos ($628,64), porém com ocupação média inferior (55,9%), enquanto Bronx (2.694 anúncios) e Staten Island (949 anúncios) representam nichos de menor volume e menor giro anual.

---

## Arquitetura e Modelagem de Dados (Star Schema)

Para otimizar a compressão do motor VertiPaq, evitar ambiguidades de filtro e simplificar as expressões DAX, a tabela original (`Staging_Airbnb`) foi normalizada em um modelo dimensional **Star Schema** composto por uma tabela fato, quatro dimensões e uma tabela dedicada às medidas:

![Modelagem Star Schema](img/star-schema.png)

| Tabela | Tipo | Granularidade e Descrição | Principais Campos |
| :--- | :--- | :--- | :--- |
| **`fAnuncios`** | Fato | Um registro por anúncio listado na plataforma. Armazena métricas quantitativas, coordenadas e chaves estrangeiras. | `id`, `location_id`, `host_id`, `property_id`, `last_review`, `price`, `service_fee`, `minimum_nights`, `number_of_reviews`, `review_rate_number`, `availability_365`, `lat`, `long` |
| **`dLocalizacao`** | Dimensão | Hierarquia geográfica única por distrito e bairro de Nova York. | `location_id` (PK), `neighbourhood_group`, `neighbourhood` |
| **`dAnfitrioes`** | Dimensão | Cadastro único dos anfitriões e status de validação documental. | `host_id` (PK), `host_name`, `host_identity_verified` |
| **`dPerfilImovel`** | Dimensão | Combinação única das características operacionais e regras da hospedagem. | `property_id` (PK), `room_type`, `cancellation_policy`, `instant_bookable` |
| **`dCalendario`** | Dimensão | Dimensão temporal gerada dinamicamente para análise histórica das avaliações. | `Date` (PK), `Ano`, `Mês`, `Nome do Mês`, `Trimestre` |
| **`_Medidas`** | Medidas | Tabela exclusivamente organizacional para armazenamento centralizado das fórmulas DAX. | KPIs financeiros, operacionais, de volume e qualidade |

---

## Pipeline de ETL e Qualidade de Dados

Todo o tratamento foi implementado em linguagem **M** no Power Query antes da carga no modelo analítico:

1. **Saneamento e Padronização Categórica:**
   * Correção de inconsistências ortográficas presentes na base bruta, unificando registros grafados como `"Manhatan"` em `"Manhattan"` na dimensão `dLocalizacao`.
   * Substituição de valores ausentes ou vazios em atributos textuais (`host_name`, `neighbourhood_group`, `cancellation_policy`) pelo rótulo padronizado `"Não Informado"`, preservando a integridade referencial entre fato e dimensões.
2. **Reconstrução de Coordenadas Geográficas (`lat` e `long`):**
   * Na ingestão inicial, os valores decimais de latitude e longitude perdiam o separador decimal devido à diferença de localidade regional (`pt-BR` vs. `en-US`).
   * Foi aplicado tratamento via manipulação de strings (`Text.Insert`) combinado com conversão tipada explícita em cultura norte-americana (`Number.FromText(..., "en-US")`), restaurando a precisão exata das coordenadas em Nova York (`40.xxxxx` e `-73.xxxxx` / `-74.xxxxx`).
3. **Tratamento de Tipos e Remoção de Ruídos:**
   * Limpeza de símbolos monetários e conversão de `price` e `service_fee` para tipo numérico decimal.
   * Tratamento de erros de conversão e exclusão de colunas redundantes da `fAnuncios` após a criação das chaves substitutas (`location_id` e `property_id`).

---

## Dicionário de Medidas DAX

As métricas abaixo foram desenvolvidas na tabela `_Medidas` para garantir consistência de cálculo em todos os visuais e filtros:

```dax
Total Anuncios = COUNTROWS(fAnuncios)

Total Anfitrioes = DISTINCTCOUNT(fAnuncios[host_id])

Preco Medio = AVERAGE(fAnuncios[price])

Taxa Servico Media = AVERAGE(fAnuncios[service_fee])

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

Total Avaliacoes = SUM(fAnuncios[number_of_reviews])

Minimo Noites Medio = AVERAGE(fAnuncios[minimum_nights])

Taxa Verificados = 
DIVIDE(
    CALCULATE(
        [Total Anuncios],
        dAnfitrioes[host_identity_verified] = "verified"
    ),
    [Total Anuncios],
    0
)

Taxa Reserva Instantanea = 
DIVIDE(
    CALCULATE(
        [Total Anuncios],
        dPerfilImovel[instant_bookable] = "true"
    ),
    [Total Anuncios],
    0
)