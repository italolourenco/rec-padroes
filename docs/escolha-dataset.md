# Escolha do Dataset: Pima Indians Diabetes Database

## 1. Contexto e motivo da escolha

Para o trabalho de Reconhecimento de Padrões (ver [parte-01.md](parte-01.md)), foi
escolhido o **Pima Indians Diabetes Database**.

- **Fonte:** [Kaggle — Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
- **Tarefa:** classificação binária — prever se uma paciente tem diabetes (`Outcome` = 0/1).

O enunciado deixa explícito que **"um notebook que utiliza bem e justifica de forma
convincente uma única técnica pode receber nota máxima, desde que demonstre um
entendimento profundo e uma execução impecável"**. A estratégia, portanto, é ir fundo
em **uma técnica principal**, bem justificada, em vez de empilhar modelos
superficialmente.

O Pima é o dataset ideal para essa estratégia porque:

- É **pequeno e simples** o suficiente para concentrar o esforço na *profundidade* da
  análise (e não na infraestrutura/pré-processamento pesado);
- Mesmo assim, oferece material genuíno para **todas as etapas da rubrica**: tratamento
  de faltantes, normalização, EDA, modelagem, validação cruzada, matriz de confusão e
  curva ROC.

## 2. Descrição do dataset

- **768 amostras** (linhas), todas de mulheres de ascendência Pima com 21+ anos.
- **8 atributos preditores**, todos numéricos:

| Feature | Descrição |
|---|---|
| `Pregnancies` | Número de gestações |
| `Glucose` | Concentração de glicose plasmática (teste de tolerância) |
| `BloodPressure` | Pressão arterial diastólica (mm Hg) |
| `SkinThickness` | Espessura da dobra cutânea do tríceps (mm) |
| `Insulin` | Insulina sérica de 2h (mu U/ml) |
| `BMI` | Índice de massa corporal (kg/m²) |
| `DiabetesPedigreeFunction` | Função de histórico familiar de diabetes |
| `Age` | Idade (anos) |

- **Alvo:** `Outcome` — 1 (diabetes) ou 0 (não). Aproximadamente **35% positivos**.

## 3. Pontos fortes

- **Dados faltantes "escondidos":** valores `0` em `Glucose`, `BloodPressure`,
  `SkinThickness`, `Insulin` e `BMI` são fisiologicamente impossíveis e representam, na
  verdade, ausência de medição. Isso permite uma seção de **tratamento de faltantes**
  rica e autoexplicativa (detectar → justificar → imputar), exatamente o que a rubrica
  valoriza.
- **Tudo numérico:** demonstra **normalização/padronização** de forma natural e
  necessária para técnicas sensíveis à escala (Regressão Logística, KNN, SVM).
- **Tamanho pequeno e rápido:** libera tempo para aprofundar interpretação, validação e
  visualizações em vez de lutar com volume de dados.
- **Cobre toda a rubrica** com um único modelo bem explicado.
- **Domínio interpretável:** features clínicas permitem uma narrativa convincente
  (ex.: glicose e BMI como fatores de maior peso).

## 4. Pontos fracos

- **Dataset muito conhecido:** risco de parecer genérico — compensa-se com profundidade
  de análise e interpretação, não com originalidade do dado.
- **Pequeno (768 linhas):** resultados podem ter variância alta; **validação cruzada é
  essencial** para conclusões robustas.
- **Leve desbalanceamento (~35% positivos):** acurácia sozinha é enganosa; é preciso
  reportar precisão, recall, F1 e AUC.
- **Qualidade dos dados:** alguns campos (`Insulin`, `SkinThickness`) têm muitos zeros
  (faltantes), exigindo decisão cuidadosa de imputação.

## 5. Pontos de atenção para a execução

1. **Tratar zeros como `NaN`** nas colunas onde 0 é impossível (`Glucose`,
   `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`) antes de qualquer análise.
   Documentar a quantidade de faltantes por coluna.
2. **Evitar *data leakage* na imputação e na padronização:** ajustar imputador e scaler
   **apenas no conjunto de treino** (idealmente via `Pipeline` do scikit-learn) e
   aplicar ao teste. Nunca calcular médias/medianas usando o dataset inteiro.
3. **Padronização dentro do pipeline/validação cruzada**, para que cada *fold* recalcule
   as estatísticas só com seus dados de treino.
4. **Escolher e justificar UMA técnica principal** (ex.: Regressão Logística pela
   interpretabilidade dos coeficientes/odds ratio, ou Random Forest pela importância de
   features). Comparações com outros estimadores são bem-vindas, mas a profundidade deve
   estar na técnica escolhida.
5. **Métricas além da acurácia:** dado o desbalanceamento, reportar precisão, recall,
   F1 e AUC-ROC; discutir o trade-off (em saúde, recall costuma ser prioritário).
6. **Validação cruzada (k-fold estratificado)** para estimar desempenho de forma robusta
   dado o tamanho pequeno.
7. **Visualização de resultados:** matriz de confusão e curva ROC obrigatórias;
   considerar curva precision-recall.
8. **Reprodutibilidade:** fixar `random_state`/seed, listar versões de bibliotecas
   (`requirements.txt`) e deixar o notebook executável de ponta a ponta.
9. **Células autoexplicativas:** comentar o *porquê* de cada decisão, não só o *o quê*,
   demonstrando domínio das técnicas.

## 6. Próximos passos

- Baixar o dataset do Kaggle e montar o esqueleto do notebook seguindo a estrutura da
  rubrica em [parte-01.md](parte-01.md).
- Definir a técnica principal e os estimadores de comparação.
