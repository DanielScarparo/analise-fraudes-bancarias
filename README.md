# 💳 Detecção de Fraudes em Cartões de Crédito com Machine Learning

## 📌 Descrição do Projeto
A fraude em cartões de crédito é um dos maiores desafios enfrentados pelas instituições financeiras. O principal obstáculo técnico neste tipo de problema é o **extremo desbalanceamento dos dados**, onde as transações fraudulentas representam uma fração minúscula do volume total.

Este projeto tem como objetivo desenvolver um pipeline de Machine Learning de ponta a ponta para identificar fraudes com alta precisão, focando na métrica de **Recall** para minimizar o prejuízo financeiro causado por falsos negativos.

## 🛠️ Tecnologias e Técnicas Utilizadas
* **Linguagem:** Python
* **Manipulação de Dados:** Pandas, Numpy
* **Machine Learning:** Scikit-Learn, Random Forest, XGBoost
* **Tratamento de Desbalanceamento:** SMOTE (Synthetic Minority Over-sampling Technique) e otimização nativa via hiperparâmetros (`scale_pos_weight`).
* **Otimização de Modelos:** GridSearchCV
* **Explicabilidade (XAI):** SHAP Values

## 📊 Principais Resultados
Em vez de depender da Acurácia (que é enganosa neste cenário), o projeto avaliou os modelos utilizando *Precision-Recall* e *Recall*. 

Duas abordagens foram testadas:
1. **Random Forest com SMOTE:** Os dados sintéticos foram gerados estritamente na base de treino para evitar *Data Leakage*.
2. **XGBoost Otimizado (Modelo Campeão):** Treinado na base original, mas lidando com o desbalanceamento através do peso de classes (`scale_pos_weight`). Após o *GridSearchCV*, o modelo atingiu um excelente equilíbrio na detecção, garantindo que a vasta maioria das fraudes fosse bloqueada.

Para garantir que o modelo seja interpretável pela área de negócios e compliance, foi utilizado o **SHAP**, permitindo entender o impacto direcional de cada variável na decisão de bloqueio da transação.

## 🚀 Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone [https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git](https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git)