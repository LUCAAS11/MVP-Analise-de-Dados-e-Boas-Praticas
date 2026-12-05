# MVP — Análise de Dados e Boas Práticas

Análise exploratória rigorosa e preparação reproduzível de dados para futura modelagem preditiva de **classificação binária supervisionada** (adesão de clientes a depósitos a prazo em campanhas de telemarketing bancário).

Projeto desenvolvido como entrega do **MVP da disciplina de Análise de Dados e Boas Práticas** (Pós-Graduação em Ciência de Dados e Analytics — PUC-Rio).

---

## Links de Acesso

- **Notebook no Google Colab:** [Abrir no Google Colab](https://colab.research.google.com/drive/1TgwXSWt4JuyZakEb56AhrdfjJ7n4nV5Q)
- **Notebook no repositório:** `MVP_Analise_de_Dados_e_Boas_Praticas_Lucas_Assis.ipynb`
- **Base de dados (URL raw):** `bank-additional-full.csv`

---

## Sobre o Problema e os Dados

- **Fonte:** *Bank Marketing Dataset* — UCI Machine Learning Repository (Moro, Rita & Cortez, 2014), versão `bank-additional-full.csv` (Licença CC BY 4.0).
- **Dimensões originais (`df_raw`):** 41.188 registros × 21 colunas (maio/2008 a novembro/2010, em ordem cronológica).
- **Unidade de observação:** um registro de campanha de contato com um cliente.
- **Variável-alvo (`y`):** adesão ao depósito a prazo (`no`: 88,73% | `yes`: 11,27%).
- **Escopo:** auditoria de qualidade, análise exploratória orientada a hipóteses (H1–H3) e pipeline de pré-processamento sem vazamento (*data leakage*), sem treinamento de modelos de Machine Learning.

---

## Principais Achados da Análise Exploratória

- **Mudança de regime temporal:** a conversão evoluiu de 4,84% em 2008 (27.690 contatos) para 19,48% em 2009 (11.440) e 52,14% em 2010 (2.058), evidenciando forte deslocamento de taxa-base (*prior shift*) ao longo do tempo.
- **H1 (Histórico e intensidade):** clientes com sucesso em campanha anterior (`poutcome = success`) atingiram 65,11% de adesão contra 8,83% em `nonexistent`; o aumento de tentativas na campanha atual (`campaign`) acompanhou queda de 13,04% (1 contato) para 3,11% (11+ contatos).
- **H2 (Contexto macroeconômico):** contatos convertidos concentraram-se em patamares inferiores de `euribor3m` (mediana de 1,266% vs. 4,857%) e `nr.employed` (5.099,1 mil vs. 5.195,8 mil), com forte colinearidade entre os indicadores macroeconômicos (ρ de Spearman > 0,92).
- **H3 (Perfil e canal):** `cellular` converteu quase o triplo de `telephone` (14,74% vs. 5,23%); `student` (31,43%) e `retired` (25,23%) lideraram por ocupação; e a idade (`age`) apresentou padrão não linear em "U" (23,97% em 17–24 anos, 8,65% em 35–54 e 47,21% em 65+).
- **Qualidade e vazamento:** 0 `NaN` explícitos, mas ausências implícitas codificadas como `"unknown"` em 6 colunas (destaque para `default`, com 20,87%); código sentinela `pdays = 999` em 96,32% da base; 12 duplicidades exatas; e vazamento pós-evento severo em `duration` (mediana de 449,0 s em `yes` superando o 90º percentil de `no`, 447,0 s).

---

## Pré-processamento e Prevenção de Vazamento

Todas as transformações que estimam parâmetros foram ajustadas (`fit`) exclusivamente sobre o conjunto de treino após o particionamento cronológico:

1. **Higienização e Split Temporal (80/20):** remoção das 12 duplicidades exatas e exclusão de `duration`, seguida de holdout cronológico (`X_train`: 32.940 linhas; `X_test`: 8.236 linhas), evitando vazamento de regimes futuros.
2. **D1 — Ausências implícitas (`"unknown"`):** preservadas como categoria explícita após comparação quantitativa com imputação pela moda no treino (que inflaria `default = no` para 99,99% e diluiria o sinal de adesão).
3. **D2 — Código sentinela (`pdays = 999`):** decomposto em `pdays_valido` (binária) e `pdays_faixa` (ordinal em 3 níveis), eliminando a distorção de escala do valor `999`.
4. **D3 — Escalonamento e Codificação:** `ColumnTransformer` com `StandardScaler` (comparado quantitativamente ao `MinMaxScaler`, sob o qual 98,52% de `euribor3m` no teste temporal saiu de `[0, 1]`), `OrdinalEncoder` e `OneHotEncoder(handle_unknown="ignore")` (absorvendo com segurança a categoria inédita `month = 'sep'` no teste).
5. **Estado final validado:** matrizes `X_train_prep` (32.940 × 55) e `X_test_prep` (8.236 × 55), 100% `float64`, 0 `NaN` e aprovadas em 12 asserções automatizadas de integridade.

---

## Como Reproduzir

O notebook carrega os dados diretamente via HTTPS a partir da URL `raw` pública deste repositório (sem arquivos locais ou credenciais):

1. Abra o notebook pelo link do **Google Colab** acima ou clone este repositório.
2. Execute **Ambiente de execução → Reiniciar sessão e executar tudo**.

### Ambiente Testado

- **Python:** 3.13.18
- **Pandas:** 2.2.3 | **NumPy:** 2.4.6 | **Matplotlib:** 3.10.0 | **Seaborn:** 0.13.2 | **Scikit-Learn:** 1.6.1
- **Semente aleatória fixada:** `RANDOM_STATE = 42`

---

## Estrutura do Repositório

```text
.
├── MVP_Analise_de_Dados_e_Boas_Praticas_Lucas_Assis.ipynb   # Notebook completo (relatório, código e gráficos)
├── bank-additional-full.csv                                 # Base original espelhada sem alterações
└── README.md                                                # Documentação do repositório
