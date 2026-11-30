# Desafio 02 - Análise de Vendas de uma Loja no ano de 2025

# Introdução
O dataset escolhido é de uma loja de eletrônicos fictícia, o objetivo é analisar o desempenho das vendas no ano de 2025.

# Perguntas
1. **Como foi o desempenho das vendas ao longo do ano de 2025?**
2. **Como doi o desempenho das vendas nos meses de Novembro e Dezembro?**
3. **Qual foi o Faturamento, Lucro, Margem de Lucro de 2025?**
4. **Qual foi o top 10 produtos mais vendidos?**
5. **Qual canal de vendas teve melhor desempenho?**

# Arquivos
- `data/techstore.csv`: base de dados utilizada
- `desafio02.ipynb`: notebook com a análise completa
- `requirements.txt`: bibliotecas necessárias para executar o notebook

# Descrição do Dataset

| **Variável**      | **Descrição**                                 | **Tipo**          |
| ----------------- | --------------------------------------------- | ----------------- |
| `ID_Pedido`       | Identificador do pedido                       | Texto             |
| `Data`            | Data da venda                                 | Data              |
| `Categoria`       | Categoria do produto (5)                      | Categórica        |
| `Produto`         | Produto vendido (19)                          | Categórica        |
| `Quantidade`      | Unidades no pedido (1 a 3)                    | Numérica discreta |
| `Preco_Unitario`  | Preço unitário final já com desconto (R$)     | Numérica          |
| `Desconto_Pct`    | Desconto concedido (0, 5, 10, 15, 20, 25, 30) | Numérica discreta |
| `Valor_Total`     | Valor da venda já com desconto (R$)           | Numérica          |
| `Custo_Total`     | Custo do pedido (R$)                          | Numérica          |
| `Lucro`           | `Valor_Total` − `Custo_Total (R$)`            | Numérica          |
| `Canal_Venda`     | Site, Mercado Livre, Amazon, Loja SP, Loja RJ | Categórica        |
| `Regiao`          | Região do cliente (5)                         | Categórica        |
| `Forma_Pagamento` | Crédito, Débito, PIX ou Boleto                | Categórica        |


# Teste de Hipótese
- **Hipótese nula (H₀)** - Não existe diferença estatisticamente significativa no faturamento médio mensal entre o primeiro e o segundo semestre de 2025.

- **Hipótese alternativa (H₁)** - Existe diferença estatisticamente significativa no faturamento médio mensal entre o primeiro e o segundo semestre de 2025.

- **Nível de significância** - $\alpha = 0,05$.

# Conclusões do Projeto






