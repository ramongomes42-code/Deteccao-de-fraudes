# Detecção de Fraudes em Transações

Projeto de ciência de dados para identificar transações financeiras fraudulentas com técnicas de Machine Learning.

## Sobre o projeto

O conjunto de dados é altamente desbalanceado: apenas uma pequena parte das transações corresponde a fraudes. Por isso, o projeto avalia a capacidade dos modelos não apenas pela acurácia, mas também por métricas como precisão, recall e F1-score.

## Etapas desenvolvidas

- Análise e preparação dos dados
- Engenharia de características
- Divisão em conjuntos de treino e teste
- Teste de modelos de classificação
- Balanceamento de dados
- Ajuste de limiar de classificação
- Ajuste de hiperparâmetros
- Explicabilidade das previsões com SHAP

## Modelos utilizados

- Regressão Logística
- Random Forest
- XGBoost

O XGBoost obteve o melhor desempenho entre os modelos avaliados.

## Resultados

Para a detecção da classe de fraude, o XGBoost apresentou:

- Precisão: 94%
- Recall: 85%
- F1-score: 90%

A análise com SHAP identificou `V14`, `V4` e `V12` como as variáveis com maior influência nas previsões, seguidas por `V10` e `V19`.

## Tecnologias

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Imbalanced-learn
- SHAP
- Matplotlib

## Como executar

1. Instale o Python e o Jupyter Notebook.
2. Instale as dependências:

```bash
pip install pandas numpy scikit-learn xgboost imbalanced-learn shap matplotlib
```

3. Abra o notebook:

```bash
jupyter notebook
```

4. Execute o arquivo `Detecção Fraudes.ipynb`.

## Conclusão

O XGBoost foi eficaz para identificar fraudes, especialmente após o ajuste dos pesos da classe minoritária. Como o modelo não elimina completamente os falsos positivos e negativos, as suspeitas devem passar por monitoramento contínuo e revisão humana.

A análise SHAP torna as decisões do modelo mais transparentes ao mostrar quais características contribuíram para cada previsão.
