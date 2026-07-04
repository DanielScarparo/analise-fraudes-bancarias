# 🕵️‍♂️ Detecção de Fraudes em Cartões de Crédito com Machine Learning

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-F7931E?style=for-the-badge&logo=scikit-learn)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-Gradient_Boosting-red?style=for-the-badge)](https://xgboost.readthedocs.io/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas)](https://pandas.pydata.org/)

Pipeline completo de análise exploratória e modelagem preditiva desenvolvido em Python para identificar transações financeiras fraudulentas. 

O foco deste projeto é lidar com o desafio clássico de **dados altamente desbalanceados** no setor bancário, otimizando o modelo para minimizar os Falsos Negativos (fraudes não detectadas) sem prejudicar drasticamente a experiência do cliente (Falsos Positivos).

---

## 🎯 Desafio de Negócio e Solução

No contexto de cartões de crédito, transações legítimas representam a esmagadora maioria dos dados (frequentemente >99%). Treinar um modelo tradicional nesse cenário gera uma falsa precisão de 99%, pois o algoritmo simplesmente "chuta" que tudo é legítimo.

Para resolver isso, este projeto explora e compara duas abordagens avançadas:
1. **Oversampling com Random Forest:** Geração de dados sintéticos para a classe minoritária utilizando **SMOTE** (Synthetic Minority Over-sampling Technique).
2. **Cost-Sensitive Learning com XGBoost:** Penalização direta do algoritmo para erros na classe minoritária utilizando o parâmetro `scale_pos_weight`.

---

## 🚀 Destaques Técnicos e Boas Práticas (Data Science)

*   **Prevenção de Data Leakage:** O SMOTE foi aplicado estritamente *apenas no conjunto de treino*, garantindo que os dados sintéticos não vazassem para o teste, o que mascararia a real performance do modelo.
*   **Métricas Focadas no Negócio:** Ao invés da tradicional Acurácia (Accuracy), a avaliação foi pautada na curva **Precision-Recall (PR-AUC)** e no **Recall**, essenciais para contextos de anomalias.
*   **Explicabilidade do Modelo (XAI):** Utilização da biblioteca **SHAP** (SHapley Additive exPlanations) para abrir a "caixa preta" do modelo e entender quais *features* (ex: valor da transação, horário, distância) mais contribuem para a classificação de fraude, suportando decisões de negócios com transparência.

---

## 🛠️ Stack Tecnológica

O projeto foi construído utilizando as principais bibliotecas do ecossistema de dados Python (conforme `requirements.txt`):

*   **Manipulação de Dados:** `pandas`, `numpy`
*   **Visualização:** `matplotlib`
*   **Machine Learning Base:** `scikit-learn`
*   **Modelos de Árvore Avançados:** `xgboost`
*   **Tratamento de Desbalanceamento:** `imbalanced-learn`
*   **Interpretabilidade (XAI):** `shap`

---

## 📂 Estrutura do Repositório

```text
analise-fraudes-bancarias/
│
├── analise_dados.ipynb    # Notebook interativo contendo EDA, pré-processamento, modelos e SHAP
├── requirements.txt       # Mapeamento estrito das dependências e bibliotecas
└── README.md              # Documentação do projeto
````
⚙️ Instalação e Execução (Passo a Passo)
Para reproduzir este ambiente e testar os modelos localmente, siga as instruções abaixo:

1. Clonar o repositório
```Bash
git clone [https://github.com/DanielScarparo/analise-fraudes-bancarias.git](https://github.com/DanielScarparo/analise-fraudes-bancarias.git)
cd analise-fraudes-bancarias
````
2. Criar e ativar o ambiente virtual (Recomendado)
Para isolar as bibliotecas do projeto do seu ambiente global:

````Bash
# Criar ambiente virtual
python -m venv .venv

# Ativar no macOS / Linux:
source .venv/bin/activate

# Ativar no Windows:
.venv\Scripts\activate
````
3. Instalar as dependências
````Bash
pip install -r requirements.txt
````

4. Executar o Notebook
Abra o Jupyter Notebook para visualizar todo o fluxo (EDA → Pré-processamento → Treino → Avaliação → SHAP):

Bash
jupyter notebook analise_dados.ipynb

jupyter notebook analise_dados.ipynb
📊 Principais Resultados
Comparativo prático entre Random Forest (SMOTE) e XGBoost (scale_pos_weight).

Geração visual dos valores SHAP, identificando as variáveis que ativam o gatilho antifraude do algoritmo.

Estabelecimento de thresholds (limiares de decisão) focados em maximizar a detecção de fraudes reais.

🤝 Como Contribuir
Sugestões e melhorias são bem-vindas!

Abra uma Issue relatando o bug ou melhoria.

Crie uma branch: git checkout -b feature/minha-melhoria.

Para Pull Requests: inclua uma descrição clara, os resultados das métricas (se alterar parâmetros do modelo) e mantenha a documentação do notebook atualizada.

👤 Autor
Daniel Alves Scarparo Silva

Analista/Desenvolvedor explorando o poder da Arquitetura de Software e da Inteligência de Dados.
