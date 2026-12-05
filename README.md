# Análise de Dados — Airbnb NYC (Power BI)

Relatório de Business Intelligence desenvolvido para análise de oferta, precificação, ocupação estimada e avaliações de imóveis do Airbnb em Nova York.

## Modelagem de Dados

Os dados passaram por tratamento no Power Query (remoção de duplicadas em chaves primárias, padronização de campos em branco e tipagem) e foram organizados em um modelo Star Schema composto por uma tabela fato e quatro dimensões:

- **`fAnuncios` (Fato):** Contém as métricas de preço, taxa de serviço, disponibilidade anual (`availability_365`), quantidade de avaliações e notas, além das chaves estrangeiras.
- **`dLocalizacao` (Dimensão):** Agrupa os distritos (`neighbourhood_group`) e bairros (`neighbourhood`).
- **`dPerfilImovel` (Dimensão):** Reúne características do imóvel, como tipo de quarto (`room_type`), reserva instantânea, política de cancelamento e ano de construção.
- **`dAnfitrioes` (Dimensão):** Cadastro único dos anfitriões (`host_id`), nome e status de verificação de identidade.
- **`dCalendario` (Dimensão):** Tabela calendário relacionada à data da última avaliação (`last_review`) para análises temporais.

![Modelagem Star Schema no Power BI](img/star-schema.png)

## Medidas DAX (`_Medidas`)

As métricas do relatório estão centralizadas na tabela `_Medidas`:

| Medida | Descrição |
| :--- | :--- |
| `Total Anuncios` | Contagem de registros da tabela `fAnuncios` (`COUNTROWS`). |
| `Preco Medio` | Média do valor da diária (`AVERAGE`). |
| `Taxa Servico Media` | Média da taxa de serviço por anúncio. |
| `Receita Potencial Estimada` | Soma iterativa (`SUMX`) de `(price + service_fee)` multiplicada pelos dias ocupados estimados no ano (`365 - availability_365`). |
| `Taxa Ocupacao Estimada` | Proporção média de dias ocupados no ano sobre a disponibilidade total de 365 dias. |
| `Nota Media Avaliacao` | Média das notas de avaliação (`review_rate_number`). |
| `Total Avaliacoes` | Soma total das avaliações registradas (`number_of_reviews`). |

## Estrutura do Projeto

- `img/star-schema.png`: Diagrama de relacionamentos do modelo no Power BI.
- `README.md`: Documentação da arquitetura e das métricas do projeto.