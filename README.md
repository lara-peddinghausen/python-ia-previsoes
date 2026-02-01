# Classificação de Score de Crédito com IA

Este projeto foi desenvolvido durante a Jornada Python da Hashtag Treinamentos e consiste em um estudo prático de Machine Learning focado no setor bancário. O objetivo principal é automatizar o processo de definição do Score de Crédito dos clientes, utilizando Inteligência Artificial para substituir análises manuais por previsões automatizadas.

## Tecnologias
* **Python 3.12**
- **Jupyter Notebook**
* **Pandas**: Manipulação de dados.
* **Scikit-Learn**: Machine learning, pré-processamento e cálculo de acurácia.
* **Matplotlib**: Geração de gráficos para análise de variáveis.

## Modelos de Machine Learning
O projeto compara o desempenho de dois algoritmos principais:
1. **Random Forest Classifier** (Árvore de Decisão)
2. **K-Nearest Neighbors** (KNN)

## Processo de Desenvolvimento
1. **Extração**: Leitura de bases CSV.
1. **Limpeza de Dados**: Conversão de categorias de texto para números usando \`LabelEncoder\`.
2. **Treinamento**: Separação de 70% da base para treino e 30% para teste.
3. **Avaliação**: O modelo de **Árvore de Decisão** apresentou a melhor acurácia para este cenário.
4. **Predição**: Previsão de score para uma nova base de clientes.

## Análise de Variáveis
Para entender como a Inteligência Artificial toma suas decisões, foi analisada a importância de cada coluna no modelo de Árvore de Decisão.
* A variável divida_total foi o fator mais decisivo (11.9%), seguida por mix_credito e juros_emprestimo.

## Créditos
Este projeto foi desenvolvido como parte de um estudo prático durante a Jornada Python da Hashtag Treinamentos. O código base foi fornecido pelo professor e utilizado para fins de aprendizado.
