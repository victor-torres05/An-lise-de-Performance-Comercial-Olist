# Análise de Performance Comercial — Olist (E-commerce Brasileiro)

**Pergunta central:** O que impulsiona ou prejudica as vendas e a satisfação dos clientes?

Análise exploratória completa sobre o [Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) da Olist, cobrindo 99.441 pedidos realizados entre 2016 e 2018.

---

## Estrutura dos dados

| Tabela | Linhas | Descrição |
|--------|--------|-----------|
| orders | 99.441 | Pedidos e status |
| order_items | 112.650 | Itens, preços e fretes |
| reviews | 99.224 | Avaliações dos clientes |
| products | 32.951 | Catálogo de produtos |
| customers | 99.441 | Localização dos clientes |

---

## Principais achados

### Entrega e satisfação
- A mediana de entrega é de 10 dias — 75% dos pedidos chegam em até 15 dias
- A Olist entrega em média 11,8 dias antes do prazo estimado
- Entregas mais longas estão associadas a scores menores (r = -0.35 por estado)
- Estados do Norte recebem mais tarde em dias absolutos, mas com maior antecipação em relação ao prazo — AM e AP têm os maiores scores médios da base

### Avaliações
- 57% das avaliações são nota 5 — 11% são nota 1 — 68% concentradas nos extremos
- 77% das notas 1 têm comentário vs 36% das notas 5: insatisfação motiva muito mais o cliente a escrever
- O vocabulário muda com o score: termos afetivos como *excelente*, *parabéns* e *perfeito* aparecem exclusivamente nos scores 4 e 5

### Preço e categorias
- A proporção de notas 1 sobe monotonicamente com o preço: 8,6% (até R$50) → 18,3% (acima de R$500)
- Preço sozinho não explica score (r = -0.12), mas amplifica o impacto de qualquer problema
- Categorias de uso cotidiano (móveis, cama/mesa/banho) concentram scores mais baixos que categorias de nicho e prazer (livros, perfumaria, papelaria)

### Anomalia do RJ
- Score médio de 3,97 vs 4,16 da base geral
- A anomalia persiste após controlar por tempo de entrega, frete relativo, mix de categorias e mix de sellers
- 68% dos sellers com volume relevante performam pior no RJ do que em outros estados
- Causa não identificável com os dados disponíveis — possíveis fatores: logística de última milha ou perfil de expectativa do consumidor

### Produtos sem categoria
- 610 produtos com cadastro de marketing vazio (sem nome, foto ou descrição)
- Score médio de 3,15 vs 4,04 da base — 32% dos pedidos cancelados ou indisponíveis

---

## Tecnologias

- Python 3.x
- pandas, numpy, matplotlib, seaborn, wordcloud

---

## Como reproduzir

```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
cd nome-do-repositorio
pip install -r requirements.txt
jupyter notebook
```

---

## Fonte dos dados

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — disponível no Kaggle sob licença CC BY-NC-SA 4.0.

---

# Commercial Performance Analysis — Olist (Brazilian E-Commerce)

**Central question:** What drives or hinders sales and customer satisfaction?

Full exploratory analysis of the [Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) by Olist, covering 99,441 orders placed between 2016 and 2018.

---

## Dataset structure

| Table | Rows | Description |
|-------|------|-------------|
| orders | 99,441 | Orders and status |
| order_items | 112,650 | Items, prices and freight |
| reviews | 99,224 | Customer reviews |
| products | 32,951 | Product catalog |
| customers | 99,441 | Customer location |

---

## Key findings

### Delivery and satisfaction
- Median delivery time is 10 days — 75% of orders arrive within 15 days
- Olist delivers on average 11.8 days ahead of the estimated deadline
- Longer deliveries are associated with lower scores (r = -0.35 by state)
- Northern states receive orders later in absolute days, but with greater anticipation relative to the estimated deadline — AM and AP have the highest average scores in the dataset

### Reviews
- 57% of reviews are 5-star — 11% are 1-star — 68% concentrated at the extremes
- 77% of 1-star reviews include a comment vs 36% of 5-star reviews: dissatisfaction is a much stronger motivator for writing
- Vocabulary shifts with score: affective terms like *excellent*, *congratulations* and *perfect* appear exclusively in scores 4 and 5

### Price and categories
- The proportion of 1-star reviews rises monotonically with price: 8.6% (under R$50) → 18.3% (above R$500)
- Price alone does not explain score (r = -0.12), but amplifies the impact of any problem
- Everyday-use categories (furniture, bed/bath) concentrate lower scores than niche and pleasure categories (books, perfumery, stationery)

### Rio de Janeiro anomaly
- Average score of 3.97 vs 4.16 for the overall dataset
- The anomaly persists after controlling for delivery time, relative freight, category mix and seller mix
- 68% of sellers with relevant volume perform worse in RJ than in other states
- Root cause not identifiable with available data — possible factors: last-mile logistics or consumer expectation profile

### Products without category
- 610 products with empty marketing records (no name, photo or description)
- Average score of 3.15 vs 4.04 for the dataset — 32% of orders canceled or unavailable

---

## Technologies

- Python 3.x
- pandas, numpy, matplotlib, seaborn, wordcloud

---

## How to reproduce

```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
cd nome-do-repositorio
pip install -r requirements.txt
jupyter notebook
```

---

## Data source

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — available on Kaggle under CC BY-NC-SA 4.0 license.
