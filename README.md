# analise-comportamento-compra
# Análise de Densidade de Pedidos (Perfil B2B) 📊

##  Objetivo
Identificar comportamentos atípicos de compra no banco de dados **AdventureWorks**, detectando clientes que realizam um alto volume de pedidos (3 ou mais) em um único dia. Esta análise é fundamental para identificar perfis de revendedores (B2B) ou monitorar possíveis anomalias operacionais.

## Tecnologias e Conceitos
* **Linguagem:** SQL (T-SQL)
* **Banco de Dados:** AdventureWorks (Tabela `Sales.SalesOrderHeader`)
* **Recursos Avançados:** * **CTEs (Common Table Expressions):** Para organização e legibilidade do código.
    * **Window Functions (`RANK`):** Para classificar os maiores volumes, permitindo empates técnicos.
    * **Agrupamentos e Filtros:** Uso de `GROUP BY` e `HAVING` para isolar a métrica de densidade diária.

## Lógica do Script
O script realiza a contagem de `SalesOrderID` por cliente e data. Através do `HAVING Count(soh.SalesOrderID) >= 3`, filtramos apenas o comportamento de interesse. O ranking final destaca os "Top 3" níveis de volume de compras registrados na base.

## Como Visualizar
O script principal está localizado na pasta `/scripts/analise_pedidos_simultaneos.sql`.
