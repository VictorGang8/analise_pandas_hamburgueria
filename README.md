# Análise de vendas de uma hamburgueria

Projeto de análise exploratória de dados de vendas usando Python e Pandas. O notebook carrega o CSV, calcula o valor total de cada registro e explora o faturamento por produto, categoria, dia da semana e forma de pagamento, além de apresentar gráficos.

## Arquivos

- `analise.ipynb`: notebook com a análise e os gráficos.
- `vendas-hamburgueria.csv`: dados de vendas usados pelo notebook.

## Requisitos

- Python 3
- pandas
- matplotlib
- Jupyter Notebook ou JupyterLab

Instale as bibliotecas necessárias:

```bash
python -m pip install pandas matplotlib notebook
```

## Como executar

1. Abra um terminal na pasta do projeto.
2. Inicie o Jupyter:

   ```bash
   jupyter notebook
   ```

3. Abra `analise.ipynb`.
4. Execute as células em ordem, começando pela leitura de `vendas-hamburgueria.csv`.

Mantenha o CSV na mesma pasta do notebook para que o caminho relativo funcione.

## Análises incluídas

- Inspeção inicial dos dados, dimensões, colunas e tipos.
- Criação da coluna `valor_total` a partir de quantidade e preço unitário.
- Verificação de valores ausentes e linhas duplicadas.
- Faturamento total e quantidade total vendida.
- Ranking de produtos e faturamento por categoria.
- Faturamento por data e por dia da semana.
- Faturamento por forma de pagamento e tabela cruzada de categoria e pagamento.
- Gráficos de faturamento por produto e por dia da semana.

## Principais resultados observados

Com os dados atuais do CSV:

- Faturamento total: **R$ 1.107,00**.
- Quantidade total vendida: **70 unidades**.
- Produto com maior faturamento: **X-Burguer**, com **R$ 330,00**.
- Categoria com maior faturamento: **Lanche**, com **R$ 705,00**.
- Dia com maior faturamento: **sábado**, com **R$ 318,00**.
- Forma de pagamento com maior faturamento: **Pix**, com **R$ 685,00**.

Os dados cobrem apenas uma semana, então os resultados descrevem este período e não necessariamente representam padrões de longo prazo. Cada linha é um registro de venda de um produto; portanto, o valor médio por linha não deve ser interpretado como valor médio por pedido ou cliente.
