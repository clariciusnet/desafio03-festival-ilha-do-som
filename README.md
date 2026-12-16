# 🎵 Desafio 03 — O Mistério do Festival Ilha do Som

## 📌 Sobre o projeto

O projeto tem como objetivo investigar os fatores que contribuíram para o prejuízo de aproximadamente 25% nas operações de bares e alimentação do Festival Ilha do Som, realizado em São Luís - MA, apesar do esgotamento dos ingressos.

A análise busca identificar problemas relacionados a filas, estoque e pagamentos, cruzando os relatos do público com os dados de vendas dos dias 14 e 15 de novembro de 2026.

## 👥 Integrantes da equipe

| Integrante | Trilha |
|---|---|
| Gabriel de Alencar Araujo | Ciência de Dados |
| Mário Henrique Bezerra Rocha | Ciência de Dados |
| Adriele Frazão Gonçalves | Ciência de Dados |
| Deborah Clarice Lima Silva | Ciência de Dados |
| Joalisson Fonteles | Automação e IA |
| Glenda Tereza Matos Ribeiro | Automação e IA |

## 🛠️ Ferramenta usada

**Python (Pandas)**, com Google Sheets na planilha integrada do squad.

Bibliotecas: Pandas, Matplotlib, Seaborn e OpenPyXL. Planilha integrada no Google Sheets e versionamento no GitHub.

## 📁 Estrutura do repositório

```
dados/        vendas_original.csv · relatos.csv · vendas_tratada.csv · planilha_squad_final.xlsx
analise/      analise.ipynb (executado) · requirements.txt
imagens/      mapa_vendas.png · mapa_relatos.png · bonus_*.png
relatorios/   tabelas de apoio geradas pelo notebook
```

Para reproduzir: `pip install -r analise/requirements.txt` e executar `analise/analise.ipynb` a partir da pasta `analise/`.

## 🔗 Planilha integrada do Squad

[Acessar a planilha integrada do Squad](https://docs.google.com/spreadsheets/d/1CDWqYvMlq-CDENtBIW1eOqbKSEDw6ydz7UC6hai_NIQ/edit?usp=sharing)

## ⚙️ Metodologia

A análise foi desenvolvida em Python, utilizando as seguintes etapas:

1. Importação, limpeza e padronização da base de vendas (setores, faixas horárias, estoque, valores em R$).
2. Remoção de duplicidades e validação dos registros.
3. Utilização de relatos fictícios para validação inicial da metodologia.
4. Importação e tratamento dos relatos reais coletados pela equipe de Automação.
5. Classificação dos relatos por local, faixa horária e motivo.
6. Cruzamento dos dados de vendas e reclamações dos dois dias do festival.
7. Construção dos mapas de calor.
8. Cálculo das variações percentuais de faturamento.
9. Identificação do ponto crítico e elaboração de recomendações.
10. Desenvolvimento de análises complementares.

## 📊 Resultados do tratamento dos dados

| Indicador | Resultado |
|---|---:|
| Registros originais de vendas | 134 |
| Registros após tratamento | 128 |
| Registros removidos | 6 |
| Duplicidades restantes | 0 |
| Pontos de venda | 4 |
| Faixas horárias | 4 |
| Faturamento total | R$ 225.993,47 |
| Transações recusadas | 339 |
| Total de relatos reais | 49 |
| Reclamações válidas | 39 |
| Relatos não classificados como problemas | 10 |
| IDs de relatos duplicados | 0 |
| Datas inválidas | 0 |
| Registros do cruzamento | 16 |

### Distribuição das reclamações por motivo

| Motivo | Quantidade |
|---|---:|
| Fila | 14 |
| Pagamento | 13 |
| Estoque | 12 |
| **Total** | **39** |

## 🗺️ Mapas de calor

### Mapa de calor — Vendas

Distribuição do faturamento por ponto de venda e faixa horária, considerando os dois dias do festival.

![Mapa de calor de vendas](imagens/mapa_vendas.png)

### Mapa de calor — Reclamações

Distribuição das reclamações reais por local e faixa horária.

![Mapa de calor de reclamações](imagens/mapa_relatos.png)

## 🔍 Respostas às perguntas do desafio

### 1. Onde e quando ocorreram mais reclamações?

A Praça de Alimentação apresentou a maior concentração de reclamações em uma única faixa horária, com 10 registros entre 20h e 22h, representando aproximadamente 25,64% das 39 reclamações válidas.

Considerando todas as faixas horárias, o Bar Central apresentou o maior número de reclamações, totalizando 12 registros.

### 2. Qual foi o principal motivo de reclamação em cada local?

| Local | Fila | Estoque | Pagamento | Principal motivo | Total |
|---|---:|---:|---:|---|---:|
| Bar Central | 5 | 4 | 3 | Fila | 12 |
| Bar Lagoa | 3 | 1 | 3 | Fila / Pagamento | 7 |
| Bar Palco Principal | 3 | 2 | 4 | Pagamento | 9 |
| Praça de Alimentação | 3 | 5 | 3 | Estoque | 11 |
| **Total** | **14** | **12** | **13** | — | **39** |

### 3. Onde as reclamações coincidiram com quedas nas vendas?

Foram identificadas cinco situações em que as reclamações coincidiram com reduções no faturamento em relação à faixa horária anterior.

| Local | Horário | Reclamações | Variação nas vendas |
|---|---|---:|---:|
| Praça de Alimentação | 20h - 22h | 10 | -18,53% |
| Bar Central | 22h - 00h | 5 | -33,90% |
| Bar Palco Principal | 22h - 00h | 3 | -20,02% |
| Praça de Alimentação | 22h - 00h | 1 | -20,97% |
| Bar Lagoa | 22h - 00h | 1 | -13,74% |

O principal ponto crítico identificado foi a Praça de Alimentação, entre 20h e 22h, por apresentar a maior quantidade de reclamações entre os locais e horários com queda no faturamento.

O faturamento passou de R$ 33.803,26 para R$ 27.538,66, representando uma redução de 18,53%, equivalente a R$ 6.264,60.

Nesse período, foram registradas quatro reclamações relacionadas ao estoque, três relacionadas a filas e três relacionadas a pagamentos.

## ⭐ Análises complementares — Bônus

### Bônus 1 — Média de avaliações por local e horário

A Praça de Alimentação apresentou média de 1,60 estrela entre 20h e 22h, reforçando a identificação desse período como ponto crítico.

A menor média registrada foi de 1,33 estrela no Bar Palco Principal, entre 22h e 00h.

![Mapa de calor das avaliações](imagens/bonus_media_estrelas.png)

### Bônus 2 — Concentração de reclamações por autor

Foram identificados 39 autores distintos entre as 39 reclamações válidas.

Cada autor registrou apenas uma reclamação, representando aproximadamente 2,56% do total.

Portanto, não foi identificada concentração de reclamações em um único autor.

### Bônus 3 — Evolução do faturamento

O maior faturamento ocorreu entre 20h e 22h, totalizando R$ 76.324,11.

| Faixa horária | Faturamento |
|---|---:|
| 16h - 18h | R$ 29.467,78 |
| 18h - 20h | R$ 60.887,22 |
| 20h - 22h | R$ 76.324,11 |
| 22h - 00h | R$ 59.314,36 |

![Evolução do faturamento](imagens/bonus_vendas_horario.png)

### Bônus 4 — Correlação entre reclamações e queda nas vendas

O coeficiente de correlação de Pearson foi de 0,2858, indicando uma associação linear positiva fraca entre a quantidade de reclamações e a intensidade das quedas no faturamento.

Foram analisadas 12 combinações de local e faixa horária com faturamento anterior disponível. As faixas com crescimento receberam intensidade de queda igual a zero.

A correlação não implica causalidade.

![Correlação entre reclamações e vendas](imagens/bonus_correlacao.png)

## 🚨 Resumo integrado

Os 5 campos abaixo são iguais aos da aba **Resumo** da planilha do squad (valores somando os dois dias do festival).

| Campo | Resultado |
|---|---|
| ponto_critico | Praça de Alimentação - 20h - 22h |
| principal_motivo | Estoque |
| qtd_relatos_ponto_critico | 10 |
| variacao_vendas | -18,53% |
| recomendacoes | 1) Reforçar a previsão e o monitoramento de estoque dos itens mais procurados, com reposição antes do pico. 2) Definir estoque de segurança e alertas de ruptura por barraca, especialmente entre 20h e 22h. 3) Dimensionar equipes e caixas conforme a demanda e manter alternativas de pagamento para evitar filas e desistências. |

## 💡 Recomendações para a diretoria

1. **Estoque:** reforçar a previsão e o monitoramento de estoque dos itens mais procurados, com reposição antes do pico.
2. **Estoque de segurança:** definir estoque mínimo e alertas de ruptura por barraca, especialmente entre 20h e 22h na Praça de Alimentação.
3. **Atendimento e pagamento:** dimensionar equipes e caixas conforme a demanda e manter alternativas de pagamento para evitar filas e desistências.

## 📝 Conclusão

A análise integrada dos dados de vendas e dos relatos do público identificou problemas operacionais relacionados a estoque, filas e pagamentos.

A Praça de Alimentação, entre 20h e 22h, foi identificada como o principal ponto crítico, concentrando 10 reclamações e apresentando uma redução de 18,53% no faturamento em relação à faixa horária anterior.

Os resultados indicam que melhorias na gestão de estoque, na capacidade de atendimento e na infraestrutura de pagamentos podem contribuir para reduzir problemas operacionais em futuras edições do festival.

Embora os dados demonstrem coincidências entre reclamações e quedas no faturamento, não é possível atribuir integralmente o prejuízo do evento a esses fatores sem informações adicionais.



