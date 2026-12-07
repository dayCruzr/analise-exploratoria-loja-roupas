# analise-exploratoria-loja-roupas

# Análise Exploratória de Dados — Loja de Roupas

## 1. Apresentação

Este projeto tem como objetivo realizar uma análise exploratória dos dados de uma loja de roupas, buscando entender o comportamento das vendas e identificar informações importantes para o negócio.

## 2. Base de dados

A base utilizada contém 428 pedidos e 8 colunas com informações sobre datas, canais de venda, cidades, cupons, quantidade de itens, valores e avaliações dos clientes.

## 3. Perguntas de negócio

- Qual canal de venda gera maior faturamento?
- Clientes que utilizam cupons apresentam valores de compras diferentes?
- Qual cidade apresenta maior quantidade de pedidos e faturamento?

## 4. Tratamento dos dados

Foram removidos 8 registros duplicados, padronizados os nomes dos canais, cidades e cupons, e corrigido o formato das datas. As 40 avaliações ausentes foram mantidas, pois não havia informações para preenchê-las corretamente.

## 5. Principais resultados

- O Instagram apresentou o maior faturamento entre os canais de venda.
- São Luís apresentou a maior quantidade de pedidos e o maior faturamento entre as cidades.
- O teste de Mann-Whitney indicou diferença estatisticamente significativa entre os valores dos pedidos com cupom e sem cupom (p-valor = 0,0457).

## 6. Conclusão

A análise permitiu conhecer melhor os resultados das vendas da loja, identificando os canais e as cidades com maior participação. Também foi possível observar diferenças entre os pedidos realizados com e sem cupom.

## 7. Ferramentas utilizadas

- Python
- Pandas
- Matplotlib
- Google Colab

## 8. Integrantes

- [Nome dos integrantes]
