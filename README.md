# Análise Exploratória de Dados — Loja de Roupas

## 1. A base escolhida

A base escolhida foi a de uma loja de roupas online, contendo informações sobre pedidos, canais de venda, cidades, uso de cupons, quantidade de itens, valores das compras e avaliações dos clientes.

Escolhemos essa base porque permite analisar o comportamento das vendas e entender melhor os resultados da loja, identificando quais canais e regiões apresentam maior participação no faturamento.

A base original possui 428 pedidos e 8 colunas.

## 2. Perguntas de negócio

Durante o projeto, buscamos responder três perguntas:

- Qual canal de venda gera maior faturamento?
- Existe diferença nos valores das compras realizadas com cupom e sem cupom?
- Qual cidade apresenta maior quantidade de pedidos e faturamento?

Essas perguntas são importantes porque ajudam a loja a entender onde estão suas melhores vendas, avaliar o uso de cupons e identificar as cidades com maior participação no negócio. Com essas informações, a empresa pode planejar melhor suas estratégias de vendas e divulgação.

## 3. Preparação dos dados

Antes de iniciar as análises, foi necessário organizar e limpar a base de dados.

Foram realizados os seguintes procedimentos:

- Remoção de 8 registros duplicados, ficando 420 pedidos.
- Padronização dos nomes dos canais de venda.
- Correção dos nomes das cidades.
- Padronização das respostas sobre o uso de cupons.
- Conversão da coluna de datas para o formato correto.
- Identificação de 40 avaliações ausentes, que foram mantidas porque não havia informações suficientes para preenchê-las.

Também foram identificados valores muito altos em algumas compras. Eles foram mantidos, pois não havia informações suficientes para confirmar que eram erros.

## 4. Análise

As análises foram realizadas utilizando Python, com as bibliotecas Pandas e Matplotlib.

### 4.1 Canais de venda

A análise mostrou que o Instagram apresentou o maior faturamento, com R$ 60.094,08, seguido pelo Site, com R$ 29.965,99, e pelo WhatsApp, com R$ 16.949,25.

O Instagram também apresentou a maior quantidade de pedidos, com 181 compras.

### 4.2 Uso de cupons

Na comparação entre pedidos com e sem cupom, observamos os seguintes resultados:

- Pedidos sem cupom: ticket médio de R$ 284,71.
- Pedidos com cupom: ticket médio de R$ 192,29.

O ticket mediano foi de R$ 164,57 para pedidos sem cupom e R$ 180,21 para pedidos com cupom.

Esses resultados mostram que a média e a mediana apresentam diferenças, indicando a possível influência de compras com valores muito altos.

### 4.3 Vendas por cidade

São Luís apresentou o maior resultado, com 259 pedidos e faturamento de R$ 78.081,22.

Em seguida, apareceram:

- São José de Ribamar: 87 pedidos.
- Paço do Lumiar: 55 pedidos.
- Raposa: 19 pedidos.

Assim, São Luís foi a cidade com maior participação nas vendas.

Os códigos utilizados para realizar as análises estão disponíveis no notebook deste repositório.

## 5. Estatística e visualizações

Foram utilizadas medidas estatísticas como média, mediana, mínimo, máximo e desvio padrão para compreender melhor os dados.

Também foram criados gráficos de barras para facilitar a comparação entre os canais de venda, o uso de cupons e o faturamento por cidade.

A análise mostrou que o Instagram e a cidade de São Luís tiveram os maiores resultados de faturamento.

Além disso, a diferença entre a média e a mediana dos pedidos com e sem cupom mostra que valores muito altos podem influenciar a média.

## 6. Teste de hipótese

Foi realizado o teste estatístico de Mann-Whitney para comparar os valores dos pedidos realizados com cupom e sem cupom.

As hipóteses consideradas foram:

- Hipótese inicial (H0): não existe diferença entre os grupos.
- Hipótese alternativa (H1): existe diferença entre os grupos.

O resultado do teste apresentou valor-p de **0,0457**.

Como esse valor é menor que 0,05, rejeitamos a hipótese inicial. Portanto, os resultados indicam uma diferença estatisticamente significativa entre os valores dos pedidos com cupom e sem cupom.

## 7. Conclusões

Com a análise dos dados, identificamos que o Instagram foi o canal com maior faturamento e que São Luís concentrou a maior quantidade de pedidos e o maior faturamento.

Na comparação entre pedidos com cupom e sem cupom, observamos diferenças nos tickets médios e medianos. O teste de Mann-Whitney também indicou uma diferença estatisticamente significativa entre os grupos.

Concluímos que a análise de dados pode ajudar a loja a compreender melhor suas vendas e identificar os canais e as regiões com maior participação no faturamento.

## 8. Reflexão

A utilização do Python facilitou a organização, a limpeza e a análise dos dados. Com ele, foi possível criar tabelas, calcular resultados e construir gráficos de forma mais organizada.

Uma planilha eletrônica também permitiria realizar algumas dessas tarefas, mas o Python oferece mais possibilidades para trabalhar com grandes quantidades de informações e repetir análises.

Durante a atividade, foi possível aprender na prática como tratar dados, realizar análises e interpretar resultados para responder perguntas importantes sobre uma empresa.

O trabalho foi desenvolvido individualmente, desde a preparação da base de dados até a realização das análises, criação dos gráficos e interpretação dos resultados.

## 9. Ferramentas utilizadas

- Python
- Pandas
- Matplotlib
- Google Colab

## 10. Integrante

- Dayane Baima Cruz
