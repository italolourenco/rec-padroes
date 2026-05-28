# Plano — Trabalho de Reconhecimento de Padrões (Pima Diabetes)

## Contexto

O trabalho (ver [parte-01.md](parte-01.md)) pede um Jupyter Notebook publicado no GitHub
que resolva um problema de classificação do Kaggle aplicando técnicas do curso. O dataset
já foi escolhido e justificado ([escolha-dataset.md](escolha-dataset.md)): **Pima Indians
Diabetes Database** — classificação binária (`Outcome` 0/1) com 768 amostras e 8 features
numéricas.

A nota máxima depende de **profundidade e justificativa de UMA técnica principal**, não de
empilhar modelos. Decisões já tomadas:

- **Técnica principal:** Regressão Logística (interpretabilidade — coeficientes/odds
  ratios; casa com a narrativa de padronização). KNN e Random Forest entram como
  **baselines de comparação**.
- **Dataset:** baixar `diabetes.csv` de um mirror público e salvar em `data/`.
- **Git:** repositório local preparado (init, estrutura, commits); o usuário cria o repo
  no GitHub e dá push.
- **Idioma do notebook:** Português (curso brasileiro, docs em PT).

Ambiente: **venv com Python 3.11**.

## Resultado esperado

Notebook executável de ponta a ponta (Restart & Run All), cobrindo toda a rubrica, em um
repositório local pronto para `git push`, com `requirements.txt` e `README.md`
reprodutíveis.

## Estrutura de arquivos

```
rec-padroes/
├── data/diabetes.csv          # baixado do mirror
├── diabetes_pima.ipynb        # notebook principal (na raiz, link fácil no GitHub)
├── requirements.txt           # versões fixadas
├── README.md                  # contexto + passos de reprodução
├── .gitignore                 # ignora .venv/, checkpoints, caches
└── docs/                      # já existe
```

## Tarefas

### Tarefa 0 — Ambiente, dados e esqueleto do repo
- Criar `.venv` com `/opt/homebrew/bin/python3.11 -m venv .venv`.
- Instalar: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `notebook`/`jupyter`, `ipykernel`.
- Gerar `requirements.txt` com versões fixadas (`pip freeze` filtrado para as libs diretas).
- Baixar `diabetes.csv` de mirror público com headers corretos (ex.: `plotly/datasets`);
  **validar**: 768 linhas, 9 colunas, nomes batendo com [escolha-dataset.md](escolha-dataset.md).
  Se o mirror falhar, pedir ao usuário o CSV manual.
- `git init`, criar `.gitignore` (`.venv/`, `.ipynb_checkpoints/`, `__pycache__/`) e
  `README.md` inicial.

### Tarefa 1 — Contextualização (notebook §1)
- Markdown: descrição do problema (prever diabetes), origem (Kaggle), dicionário das 8
  features e do alvo, objetivo e estratégia (foco em Regressão Logística).

### Tarefa 2 — Exploração inicial (§2)
- Carregar CSV; `head()`, `shape`, `info()`, `describe()`.
- Distribuição da classe `Outcome` (~35% positivos) → motiva métricas além da acurácia.
- Detectar e quantificar zeros fisiologicamente impossíveis em `Glucose`,
  `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`.

### Tarefa 3 — Preparação dos dados (§3)
- Substituir `0 → NaN` nas 5 colunas acima; tabela de % de faltantes por coluna.
- **Decisão anti-leakage:** imputação (mediana) e padronização (`StandardScaler`) ficam
  **dentro de um `Pipeline` do scikit-learn**, nunca aplicadas ao dataset inteiro.
- `train_test_split` **estratificado** com `random_state` fixo (test ~20%).

### Tarefa 4 — EDA visual e análise de features (§4)
- Histogramas das features; boxplots por `Outcome`; heatmap de correlação;
  pairplot de um subconjunto (Glucose, BMI, Age).
- Discussão: features de maior peso esperado (Glucose, BMI) e justificativa de mantê-las.

### Tarefa 5 — Modelagem: técnica principal (§5)
- `Pipeline`: `SimpleImputer(strategy="median")` → `StandardScaler` → `LogisticRegression`.
- Justificar a escolha (interpretabilidade clínica).
- **Validação cruzada** `StratifiedKFold` (k=5/10) com `cross_validate` reportando
  accuracy, precision, recall, F1, ROC-AUC.
- Treinar no treino completo; **interpretar coeficientes e odds ratios** (`exp(coef)`).

### Tarefa 6 — Comparação de modelos (§5, apoio)
- Mesmos pipelines para KNN e Random Forest sob a mesma CV estratificada.
- Tabela comparativa de métricas; argumentar por que a Regressão Logística é a escolha
  central (interpretabilidade vs. ganho marginal de desempenho).

### Tarefa 7 — Avaliação dos resultados (§6)
- Avaliar a Regressão Logística no **conjunto de teste**.
- Matriz de confusão; curva ROC + AUC; curva precision-recall.
- Discutir trade-off precision/recall (em saúde, recall costuma ser prioritário) e
  possível ajuste de threshold.

### Tarefa 8 — Conclusão (§7)
- Resumo dos achados (features dominantes, desempenho atingido).
- Próximos passos (mais dados, feature engineering, tuning de hiperparâmetros, outras
  técnicas).

### Tarefa 9 — Documentação e reprodutibilidade
- Garantir células autoexplicativas (markdown do *porquê*, não só do *o quê*).
- `random_state` fixo em todos os pontos estocásticos.
- `README.md`: contexto, como criar o venv, instalar `requirements.txt` e rodar o notebook.
- **Restart & Run All** sem erros do início ao fim.

### Tarefa 10 — Entrega (Git)
- Commits locais organizados (estrutura, notebook, docs).
- Fornecer ao usuário os comandos para criar o repo no GitHub e dar `push`.

## Decisões técnicas-chave
- **Sem data leakage:** todo pré-processamento (imputação + scaling) dentro de `Pipeline`,
  recalculado por fold na CV e no `fit` do treino.
- **Métricas além da acurácia** por causa do desbalanceamento (~35% positivos).
- **Reprodutibilidade:** seeds fixas, versões travadas, CSV versionado no repo (arquivo
  pequeno, ajuda a reprodução).

## Verificação
1. `data/diabetes.csv` tem 768×9 e headers corretos.
2. `pip install -r requirements.txt` em venv limpo funciona.
3. **Restart & Run All** no notebook executa sem erro de ponta a ponta.
4. Notebook contém todas as seções da rubrica de [parte-01.md](parte-01.md)
   (contextualização, preparação, EDA, modelagem + comparação + CV, avaliação com matriz
   de confusão e ROC, conclusão) com texto explicativo.
5. `git log` mostra commits limpos; repo pronto para push.
