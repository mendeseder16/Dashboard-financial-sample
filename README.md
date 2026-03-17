# Dashboard-financial-sample

Códigos DAX (Medidas Calculadas)
Crie estas medidas na aba "Modelagem" > "Nova Medida" para popular seus cartões e gráficos:
Total de Vendas:
dax
Total Sales = SUM('financials'[Sales])
Use o código com cuidado.

Total de Unidades Vendidas:
dax
Units Sold = SUM('financials'[Units Sold])
Use o código com cuidado.

Total de Lucro (Profit):
dax
Total Profit = SUM('financials'[Profit])
Use o código com cuidado.

Média de Preço de Venda:
dax
Average Sale Price = AVERAGE('financials'[Sale Price])
Use o código com cuidado.

2. Código M (Power Query)
Se você precisar transformar os dados (como renomear colunas ou alterar tipos), o Power BI gera este código automaticamente. Caso queira aplicar uma limpeza padrão via Editor Avançado:

powerquery
let
    Source = Excel.Workbook(Web.Contents("https://raw.githubusercontent.com"), null, true),
    financials_Table = Source{[Item="financials",Kind="Table"]}[Data],
    #"Changed Type" = Table.TransformColumnTypes(financials_Table,{{"Segment", type text}, {"Country", type text}, {"Product", type text}, {"Discount Band", type text}, {"Units Sold", type number}, {"Manufacturing Price", Int64.Type}, {"Sale Price", Int64.Type}, {"Gross Sales", type number}, {"Discounts", type number}, {" Sales", type number}, {"COGS", type number}, {"Profit", type number}, {"Date", type date}, {"Month Number", Int64.Type}, {"Month Name", type text}, {"Year", Int64.Type}}),
    #"Removed Columns" = Table.RemoveColumns(#"Changed Type",{"Month Number", "Month Name"})
in
    #"Removed Columns"
Use o código com cuidado.

4. Estrutura do README (Para o GitHub)
Ao postar no GitHub, use este código Markdown para organizar seu portfólio:
markdown
# Relatório de Vendas e Lucro - Power BI

# 📊 Resumo do Projeto
Este dashboard foi desenvolvido para analisar o desempenho financeiro da base 'Financial Sample'.

# Páginas do Relatório:
1. Sales Report: Focado em volume de vendas por segmento e país.
2. Profit Report: Análise de margem de lucro e performance por produto.

# 🚀 Tecnologias Utilizadas
- Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query (Linguagem M)

# 📸 Screenshots
![Página 1 - Vendas](link-da-sua-imagem-1.png)
![Página 2 - Lucro](link-da-sua-imagem-2.png)
