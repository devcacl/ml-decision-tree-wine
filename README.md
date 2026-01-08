# Introdução ao Machine Learning com Árvore de Decisão 🍷🌳

Este repositório contém um notebook desenvolvido no Google Colab como atividade introdutória à área de **Machine Learning**, utilizando um modelo de **Árvore de Decisão** aplicado ao dataset **Wine** da biblioteca `sklearn`.

## 🎯 Objetivo da Atividade

- Carregar um dataset com:
  - Múltiplos atributos (features)
  - Três classes distintas
  - Mais de 30 registros
- Realizar o mapeamento das classes para valores numéricos
- Treinar um modelo de classificação usando **DecisionTreeClassifier**
- Testar o modelo com novos valores de entrada

## 📊 Dataset Utilizado

- **Nome:** Wine Dataset
- **Fonte:** `sklearn.datasets.load_wine`
- **Registros:** 178
- **Atributos:** 13
- **Classes:** 3 tipos de vinho

A coluna original de classe (`target`) foi convertida para nomes e posteriormente codificada novamente para valores numéricos.

### Exemplo de mapeamento:
```
{'class_0': 0, 'class_1': 1, 'class_2': 2}
```

## ⚙️ Tecnologias Utilizadas
Python

Google Colab

Pandas

Scikit-learn (sklearn)

## 🧠 Modelo de Machine Learning
Algoritmo: Decision Tree Classifier

O modelo foi treinado utilizando todas as features do dataset.

Após o treinamento, foi realizada uma previsão com um novo exemplo fictício, incluindo a probabilidade de cada classe.

## ▶️ Como Executar
Abra o notebook no Google Colab:
👉 https://colab.research.google.com/drive/16I_6tfyPa8qnw_EwMn7VoAjYXytAGBd0

Execute as células em ordem para:

Carregar o dataset

Mapear as classes

Treinar o modelo

Realizar previsões
