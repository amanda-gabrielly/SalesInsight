# 📊 SalesInsight — Análise de Vendas com SQL Server e Power BI

**SalesInsight** é um projeto de análise de dados de vendas que identifica os principais fatores de faturamento por produto, categoria, cidade, vendedor e forma de pagamento.

## 🎯 Objetivo

Analisar uma base de vendas com **SQL Server** e transformar os resultados em um **dashboard no Power BI**, respondendo perguntas de negócio como: *quais produtos e categorias mais faturam? Quais cidades e vendedores mais contribuem para o resultado?*

## 📊 Dashboard

![Dashboard SalesInsight](Dashboard.png)

## 🛠️ Tecnologias utilizadas

- SQL Server (consultas e agregações)
- Power BI (dashboard e visualização de indicadores)
- Excel e CSV (criação e importação da base)

## 📂 Arquivos do projeto

| Arquivo | Descrição |
|---|---|
| `vendas.xlsx` | Base de dados criada em Excel |
| `vendas.csv` | Base em texto, utilizada para importação no SQL Server |
| `banco_vendas.sql` | Consulta principal para visualização dos dados da tabela `vendas` |
| `projeto_vendas.sql` | Consultas SQL utilizadas na análise do projeto |
| `dashboard_analise_de_vendas.pbix` | Dashboard desenvolvido no Power BI |

## 🔍 Análises realizadas

- Total de vendas e faturamento total
- Faturamento por cidade, produto e categoria
- Quantidade vendida e preço médio por produto
- Desempenho dos vendedores
- Formas de pagamento mais utilizadas

```sql
-- Exemplo: faturamento por categoria
SELECT
    Categoria,
    SUM(Faturamento) AS Faturamento_Total,
    SUM(Quantidade) AS Quantidade_Total
FROM dbo.vendas
GROUP BY Categoria
ORDER BY Faturamento_Total DESC;
```

## 📈 Principais resultados

Faturamento total analisado: **R$ 627.895,40**.

| Indicador | Resultado | Participação no faturamento |
|---|---|---|
| Categoria com maior faturamento | Informática — R$ 414.318,00 | **66%** |
| Produto com maior faturamento | Notebook — R$ 370.650,00 | **59%** |
| Vendedora com maior faturamento | Fernanda — R$ 159.844,30 | **25%** |
| Cidade com maior faturamento | Mossoró — R$ 97.328,40 | **15%** |
| Forma de pagamento mais utilizada | Boleto — 28 vendas | — |

## 💡 Insights

- **Alta concentração em um único produto:** o Notebook responde por quase **60% do faturamento**, mesmo sem ter quantidade vendida muito superior aos demais. Isso mostra o forte impacto de produtos de alto valor unitário e também um **risco de dependência** de um só item.
- **Informática domina o resultado:** a categoria representa **2 de cada 3 reais faturados**.
- **Desempenho desigual entre vendedores e cidades:** a vendedora com melhor resultado concentra **1/4 do faturamento**, o que indica oportunidade de replicar suas práticas com o restante da equipe.

## 🚀 Próximas evoluções

- Incluir análise temporal (faturamento por mês) para identificar sazonalidade
- Calcular ticket médio por vendedor e por cidade
- Publicar o dashboard no Power BI Service para visualização online

## 👩‍💻 Desenvolvedora

**Amanda Gabrielly**
Projeto desenvolvido como parte da construção de portfólio na área de Dados.
