# Reconhecimento de Padrões — Pima Indians Diabetes

Trabalho de classificação binária sobre o **Pima Indians Diabetes Database**: prever se
uma paciente tem diabetes (`Outcome` = 0/1) a partir de 8 medidas clínicas.

A análise está no notebook [`diabetes_pima.ipynb`](diabetes_pima.ipynb). A técnica
principal é a **Regressão Logística**, escolhida pela interpretabilidade (coeficientes e
*odds ratios*); KNN e Random Forest entram apenas como baselines de comparação.

## Dataset

- **Fonte:** [Kaggle — Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
- **Arquivo:** [`data/diabetes.csv`](data/diabetes.csv) — 768 amostras, 8 atributos numéricos + alvo `Outcome`.
- Detalhes e justificativa da escolha em [`docs/escolha-dataset.md`](docs/escolha-dataset.md).

## Como reproduzir

Requer Python 3.11+.

```bash
# 1. Criar e ativar o ambiente virtual
python3.11 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 2. Instalar as dependências (versões fixadas)
pip install -r requirements.txt

# 3. Abrir o notebook
jupyter notebook diabetes_pima.ipynb
```

No Jupyter, selecione o kernel **Python (rec-padroes)** (ou o interpretador do `.venv`) e
rode **Kernel → Restart & Run All**. Todas as seeds estão fixadas (`random_state=42`), de
modo que os resultados são reprodutíveis.

## Estrutura

```
.
├── data/diabetes.csv        # dataset
├── diabetes_pima.ipynb      # análise completa (notebook principal)
├── requirements.txt         # dependências com versões fixadas
├── docs/                    # enunciado, escolha do dataset e plano
└── README.md
```
