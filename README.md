# Desafio 02 — Análise de vendas de uma loja de açaí

> Projeto demonstrativo com **dados fictícios**, criado para praticar análise exploratória de dados em Python. Os resultados não representam uma loja real.

## Equipe
- Integrante 1: [preencher]
- Integrante 2: [preencher]
- Integrante 3: [preencher]

## Objetivo
Analisar as vendas de uma loja de açaí para identificar preferências dos clientes, períodos de maior faturamento e possíveis diferenças no valor gasto por clientes que compram acompanhamentos.

## Perguntas investigadas
1. Quais tamanhos e sabores de açaí são mais vendidos?
2. Em quais dias da semana a loja registra maior faturamento?
3. Clientes que compram acompanhamentos gastam, em média, mais do que clientes que não compram? (**teste de hipótese**)

## Base de dados
A pasta `dados/` contém `vendas_acai_original.csv`, uma base fictícia com mais de 300 registros. A base original foi preservada sem alterações. Cada linha representa uma venda e contém identificador, data e hora, tamanho, sabor, acompanhamento, forma de pagamento e valor da venda.

## Preparação
O notebook verifica dimensões, tipos de dados, valores ausentes e duplicados. Em seguida, converte a coluna de data, remove duplicatas e trata registros incompletos para a análise. A base original permanece intacta; a limpeza é feita em memória no notebook.

## Principais análises
- Frequência de vendas por tamanho e sabor.
- Faturamento por dia da semana.
- Comparação do valor médio das vendas com e sem acompanhamento.
- Estatística descritiva, gráficos e teste t de Welch.

## Hipótese do teste
- **H₀ (nula):** o valor médio das vendas com acompanhamento é igual ao valor médio das vendas sem acompanhamento.
- **H₁ (alternativa):** o valor médio das vendas com acompanhamento é diferente do valor médio das vendas sem acompanhamento.

Será usado o teste t de Welch, com nível de significância de 5% (α = 0,05). O valor-p será calculado ao executar o notebook. Se p < 0,05, rejeitamos H₀; caso contrário, não temos evidência estatística suficiente para rejeitá-la.

## Como executar
1. Baixe ou descompacte este projeto.
2. Instale as dependências: `pip install -r requirements.txt`
3. Abra `analise_vendas_acai.ipynb` no Jupyter ou Google Colab.
4. Execute **Reiniciar e executar tudo**.

O notebook lê a base por caminho relativo: `dados/vendas_acai_original.csv`.

## Limitações
Os dados são simulados e foram criados para fins didáticos. Portanto, não devem ser usados para decisões comerciais reais. Uma análise de dados observacionais identifica associações, mas não prova causalidade.
