# Projeto de Ciência de Dados — Previsão de Demanda de Táxis por Hora

## 1. Visão Geral

Este projeto tem como objetivo prever a quantidade de pedidos de táxi para a próxima hora em aeroportos utilizando técnicas de modelagem preditiva para séries temporais.

A empresa **Sweet Lift Taxi** deseja melhorar o equilíbrio entre oferta e demanda de motoristas durante horários de pico. Para isso, foi desenvolvido um modelo capaz de estimar o volume de solicitações futuras com base no histórico de pedidos.

O projeto envolve preparação dos dados, análise exploratória, criação de variáveis temporais (features de série temporal), treinamento de modelos de machine learning e avaliação de desempenho.

---

## 2. Problema de Negócio

Durante horários de maior movimento nos aeroportos, a empresa enfrenta dificuldade em garantir motoristas suficientes para atender todos os passageiros.

A previsão antecipada da demanda permite:

- Planejar melhor a distribuição de motoristas
- Reduzir tempo de espera dos passageiros
- Aumentar a eficiência operacional
- Maximizar a receita durante horários de pico

Objetivo do projeto:

Construir um modelo que preveja o número de pedidos de táxi para a próxima hora com **RMSE inferior a 48** no conjunto de teste.

---

## 3. Descrição dos Dados

O conjunto de dados contém registros históricos de pedidos de táxi em aeroportos ao longo do tempo.

Principais características dos dados:

- Registro temporal de solicitações de táxi
- Série temporal com frequência original menor que uma hora
- Necessidade de **reamostragem para frequência horária**

Etapas de preparação:

- Conversão da coluna de data para formato datetime
- Ordenação temporal
- Reamostragem dos dados para intervalos de **1 hora**
- Criação de variáveis derivadas para modelagem

---

## 4. Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Ferramentas de manipulação de séries temporais

---

## 5. Metodologia

### 5.1 Preparação dos Dados

- Conversão e organização das datas
- Reamostragem dos dados em frequência horária
- Criação de variáveis de **lag (defasagem temporal)**
- Criação de médias móveis para capturar tendências
- Separação entre dados de treino e teste preservando a ordem temporal

---

### 5.2 Análise Exploratória

A análise exploratória buscou identificar padrões temporais relevantes:

- Tendência geral da demanda
- Sazonalidade ao longo do tempo
- Variações em horários específicos
- Possíveis padrões semanais ou diários

Visualizações gráficas foram utilizadas para compreender o comportamento da série temporal.

---

### 5.3 Engenharia de Atributos

Foram criadas variáveis importantes para melhorar a capacidade preditiva do modelo:

- **Features de lag** (valores da série em períodos anteriores)
- **Médias móveis**
- Possíveis variáveis temporais derivadas (hora, dia da semana)

Essas variáveis ajudam os modelos a capturar dependências temporais.

---

### 5.4 Modelagem

Foram testados diferentes algoritmos de machine learning para previsão da demanda:

- Regressão Linear
- Random Forest
- Gradient Boosting
- XGBoost

Os modelos foram treinados utilizando apenas dados passados para evitar vazamento de informação temporal.

---

### 5.5 Avaliação

Métrica utilizada:

**RMSE (Root Mean Squared Error)**

A exigência do projeto foi:

RMSE no conjunto de teste **inferior a 48**.

---

## 6. Resultados

O melhor desempenho foi obtido com o modelo **XGBoost**, que alcançou:

RMSE aproximado **abaixo de 42** no conjunto de teste.

Esse resultado atende com folga ao critério estabelecido pelo projeto.

Observação importante:

As **features de lag** tiveram papel fundamental para capturar o comportamento temporal da série e melhorar a capacidade de previsão.

---

## 7. Impacto para o Negócio

A implementação desse modelo permite à empresa:

- Antecipar horários de alta demanda
- Incentivar motoristas a se posicionarem nos aeroportos antes do pico
- Reduzir tempos de espera para passageiros
- Melhorar a eficiência operacional da plataforma

Esse tipo de previsão é uma ferramenta estratégica para plataformas de mobilidade urbana.
