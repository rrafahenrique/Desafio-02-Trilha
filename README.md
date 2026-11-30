# Desafio 02 - Análise de Vendas de uma Loja no ano de 2025

# Introdução
O dataset escolhido é de uma loja de eletrônicos fictícia, o objetivo é analisar o desempenho das vendas no ano de 2025.

# Perguntas
1. **Como foi o desempenho das vendas ao longo do ano de 2025?**
2. **Como foi o desempenho das vendas nos meses de Novembro e Dezembro?**
3. **Qual foi o Faturamento, Lucro, Ticket Médio de 2025?**
4. **Qual canal de vendas teve melhor desempenho?**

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

## Respostas das Perguntas.

1. **Como foi o desempenho das vendas ao longo do ano de 2025?**

Ao longo do ano, foi possível observar oscilações na quantidade de vendas. Nos dois primeiros meses, janeiro e fevereiro, foram registrados os menores volumes de vendas. A partir de março, observa-se uma tendência de crescimento, que se mantém até agosto. Entretanto, novembro e dezembro apresentam os maiores volumes de vendas do ano.

2. **Como foi o desempenho das vendas nos meses de Novembro e Dezembro?**

Novembro e dezembro apresentam os maiores volumes de vendas do ano, possivelmente influenciados por eventos comerciais sazonais, como a Black Friday e o Natal.

3. **Qual foi o Faturamento, Lucro, Ticket Médio de 2025?**

Janeiro e fevereiro apresentam os menores faturamentos do período, enquanto novembro e dezembro registram os maiores resultados. Esse comportamento também é observado no lucro, embora dezembro tenha apresentado o maior valor, superando novembro. Em relação ao ticket médio, nota-se uma oscilação moderada durante o ano. 

4. **Qual canal de vendas teve melhor desempenho?**

Resultados mostraram que vendas online tiveram melhor desempenho se comparado com as lojas físicas

## Conclusão do Teste de Hipótese
Apartir do **teste t de Welch** foi possível verificar que existe diferença estatisticamente significatia no faturamento médio mensal entre o primeiro e o segundo semestre de 2025. O **teste estatístico apresentou valor-p de 0,0143**, inferior ao nível de significância estabelecido de 5%. Dessa forma, **rejeitou-se a hipótese nula**, indicando evidências estatísticas de diferença entre os faturamentos médios mensais dos dois semestres.

Conclui-se que o segundo semestre apresentou desempenho financeiro superior ao primeiro, com faturamento médio mensal aproximadamente 48,33% maior.




