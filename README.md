# SQL no atacado: dependo de um cliente grande?

Três perguntas de um diretor comercial, respondidas em SQL: onde está o dinheiro, quem pesa mais e se a empresa depende de poucos.

**Resposta curta:** de um só, não, o maior cliente é 1,4% do faturamento. Mas **112 dos 440 clientes (um em cada quatro) fazem metade dele**, e é essa carteira que precisa de dono.

![Resultado](images/hero.png)

## O que cada consulta respondeu
| Pergunta | Resultado | SQL |
|---|---|---|
| Quantos clientes por canal? | 298 de Horeca (hotel, restaurante, café) e 142 de varejo | `GROUP BY` |
| Que categoria sustenta? | Frescos 36% e mercearia 24% | `SUM` |
| Quem compra mais mercearia? | O varejo, 4,1 vezes o Horeca, por cliente | `AVG` por grupo |
| Quanto pesam os 10 maiores? | 10,6% do faturamento | `ORDER BY`, `LIMIT` |
| O varejo de Lisboa compra mercearia? | 14 de 18 passam de 10 mil | `CASE WHEN` dentro do `SUM` |
| Que porte sustenta? | Os médios, 52% dos clientes e 51% do dinheiro | `CASE WHEN` |
| A média serve de meta? | Não, só 36% dos clientes passam dela em frescos | subconsulta |
| Alguém domina um canal? | Não, no máximo 3,6% dos frescos do canal | `RANK`, `PARTITION BY` |
| **Quantos fazem metade do faturamento?** | **112 clientes, 25%** | CTE, `ROW_NUMBER`, soma acumulada |

## O que eu levaria para a reunião
Cuidar só dos dez maiores deixa quase 90% do dinheiro sem dono. A atenção tem que caber numa carteira de uns cem clientes. E o canal com mais clientes não é o que mais vale por cliente: em mercearia, o varejo merece estoque e variedade próprios.

Falta a margem por categoria. Sem ela, dá para dizer onde está o faturamento, não o lucro.

## Dados e como rodar
[Wholesale Customers](https://www.kaggle.com/datasets/smitisinghal/wholesale-customers-data), do repositório UCI: 440 clientes de um distribuidor em Portugal e quanto cada um comprou no ano em 6 categorias. A base não informa a moeda. Uma cópia está em `data/`.

`wholesale_sql_analysis.ipynb` abre no Google Colab ou no Jupyter e roda direto. O banco é SQLite.

Com a mesma base: [os perfis de compra](https://github.com/enricobernardes/wholesale-customer-segmentation) e [o painel no Power BI](https://github.com/enricobernardes/wholesale-powerbi-dashboard).

---
*Construído com apoio de IA; a pergunta de negócio, as decisões e as conclusões são minhas.*
