# Análise de Fraudes em Cartões de Crédito

**Detecção de Fraudes com Machine Learning**  
Pipeline de análise e modelagem para identificar transações fraudulentas, com foco em métricas robustas para classes desbalanceadas.

## Visão geral
Este repositório contém uma análise exploratória e um pipeline de modelagem para detecção de fraudes em transações de cartão de crédito. O trabalho prioriza **Recall** e métricas Precision-Recall devido ao forte desbalanceamento entre transações legítimas e fraudulentas. 

## Conteúdo do repositório
- **`analise_dados.ipynb`** — notebook com EDA, pré-processamento, treino e avaliação de modelos.   
- **`requirements.txt`** — dependências Python necessárias para reproduzir o ambiente.   
- **`README.md`** — este arquivo.

## Tecnologias e bibliotecas principais
- **Python 3.8+** (recomenda-se 3.8–3.11)  
- **Pandas**, **NumPy** — manipulação de dados  
- **Scikit-learn**, **XGBoost** — modelagem e avaliação  
- **Imbalanced-learn (SMOTE)** — tratamento de desbalanceamento  
- **SHAP** — explicabilidade dos modelos  
As bibliotecas exatas estão listadas em `requirements.txt`. 

## Objetivos do projeto
- Construir modelos capazes de identificar fraudes com **alto recall**.  
- Comparar abordagens: **Random Forest + SMOTE** vs **XGBoost com ajuste de peso de classes**.  
- Garantir **interpretabilidade** usando SHAP para suportar decisões de negócio. 

## Como reproduzir (passo a passo)
1. Clone o repositório:
   ```bash
   git clone https://github.com/DanielScarparo/analise-fraudes-bancarias.git
   cd analise-fraudes-bancarias
Crie e ative um ambiente virtual:

bash
python -m venv .venv
source .venv/bin/activate   # macOS / Linux
.venv\Scripts\activate      # Windows
Instale dependências:

bash
pip install -r requirements.txt
Abra e execute o notebook:

bash
jupyter notebook analise_dados.ipynb
Siga as células na ordem: EDA → pré-processamento → treino → avaliação → SHAP. 

Principais resultados (resumo)
Modelos testados: Random Forest (com SMOTE) e XGBoost (com scale_pos_weight).

Métrica foco: Precision-Recall e Recall para minimizar falsos negativos.

Explicabilidade: SHAP usado para identificar features com maior impacto nas decisões. 

Boas práticas e recomendações
Gerar dados sintéticos (SMOTE) apenas na base de treino para evitar data leakage.

Validar com cross‑validation estratificado e usar métricas de curva PR.

Documentar thresholds de decisão para produção e monitorar drift de dados.

Contribuição
Abra issues para bugs ou sugestões.

Para PRs: inclua descrição, resultados dos testes e, se alterar o notebook, atualize a seção de resultados.

Contato
Autor: Daniel Scarparo — perfil GitHub: DanielScarparo
