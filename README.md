# 🌱 Eco-Driving — Análise e Modelagem de Comportamento de Condução

Projeto de Machine Learning desenvolvido como TCC, com o objetivo de analisar dados de comportamento de condução e prever o **consumo de combustível** e o **eco score** dos motoristas.

**Dataset:** [Eco-Driving Behavior Dataset — Kaggle](https://www.kaggle.com/datasets/sonalshinde123/eco-driving-behavior-dataset)

---

## 📁 Estrutura do Projeto

```
eco-driving/
├── bases_normalizadas/
│   ├── eco_driving_standard.csv    # Base com StandardScaler
│   └── eco_driving_robust.csv      # Base com RobustScaler
├── eco_driving_score.csv           # Base original
├── etapa1_analise_exploratoria.ipynb
├── etapa2_normalizacoes_dados.ipynb
├── etapa3_aplicacao_modelos.ipynb
├── requirements.txt
└── README.md
```

---

## ⚙️ Configuração do Ambiente

### 1. Pré-requisitos

- Python 3.10 ou superior
- Git instalado

### 2. Clonar o repositório e criar a branch de trabalho

```bash
# Clonar o repositório
git clone <url-do-repositorio>
cd eco-driving

# Criar e entrar na branch de desenvolvimento
git checkout -b desenvolvimento
```

### 3. Criar o ambiente virtual (.venv)

**Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux / Mac:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

> Após ativar, o terminal exibirá `(.venv)` no início da linha.

### 4. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 5. Abrir o Jupyter

```bash
jupyter notebook
```

---

## 📓 Notebooks — Passo a Passo

### `etapa1_analise_exploratoria.ipynb`

Análise exploratória completa da base de dados seguindo a metodologia CRISP-DM.

**O que é feito:**
- Carregamento do dataset via `kagglehub`
- Mapeamento e classificação das variáveis
- Matriz de correlação entre todas as colunas
- Análise estatística descritiva: média, mediana, desvio padrão, skewness e kurtosis
- Histogramas e boxplots das variáveis
- Identificação de outliers pelo método IQR
- Verificação de valores nulos e registros duplicados
- Análise de vieses e teste de normalidade (Kolmogorov-Smirnov)

---

### `etapa2_normalizacoes_dados.ipynb`

Preparação dos dados e comparação entre métodos de normalização.

**O que é feito:**
- Leitura da base local (`eco_driving_score.csv`)
- Seleção das features: `rpm_variation`, `harsh_braking_count`, `acceleration_smoothness`
- Limpeza: verificação de nulos e duplicados
- Tratamento de outliers (decisão: manter)
- Análise de redundância via VIF (Variance Inflation Factor)
- Aplicação de três normalizações:
  - **MinMaxScaler** — escala entre 0 e 1
  - **StandardScaler** — média 0, desvio padrão 1
  - **RobustScaler** — baseado em mediana e IQR, resistente a outliers
- Comparação visual e estatística entre os métodos
- Exportação das bases normalizadas para a pasta `bases_normalizadas/`

---

### `etapa3_aplicacao_modelos.ipynb`

Treinamento e avaliação dos modelos de machine learning para os dois targets.

**O que é feito:**
- Leitura das três bases (original, Standard, Robust)
- Aplicação de 5 algoritmos × 3 bases × 2 targets = **30 experimentos**
- Algoritmos testados:
  - Regressão Linear
  - Árvore de Decisão
  - Random Forest
  - XGBoost
  - MLP (Rede Neural)
- Métricas de avaliação: R², MAE e RMSE
- Tabela comparativa consolidada com todos os resultados
- Conclusão com modelo recomendado por target:
  - `fuel_consumption` → **LinearRegression**
  - `eco_score` → **XGBoost**

---

## 📊 Resultados

| Target | Melhor Modelo | R² | MAE | RMSE |
|---|---|---|---|---|
| `fuel_consumption` | LinearRegression | 0,32 | 0,97 | 1,22 |
| `eco_score` | XGBoost | 0,78 | 7,17 | 9,02 |

---

## 🔗 Dependências Principais

| Biblioteca | Versão | Uso |
|---|---|---|
| pandas | 2.2.3 | manipulação de dados |
| numpy | 1.26.4 | operações numéricas |
| scikit-learn | 1.5.2 | modelos e pré-processamento |
| xgboost | 2.1.2 | modelo XGBoost |
| matplotlib / seaborn | 3.9.2 / 0.13.2 | visualizações |
| statsmodels | 0.14.4 | análise estatística (VIF) |
| kagglehub | 0.3.4 | download do dataset |

---

## 📝 Observações

- O dataset possui **30.000 registros** e **6 colunas**, sem valores nulos
- Foram identificados **1.203 registros duplicados** (4%) — mantidos por representarem comportamentos reais de condução
- Outliers identificados pelo método IQR foram **mantidos** pela mesma justificativa
- A normalização impacta significativamente apenas o modelo **MLP** — para os demais algoritmos, os resultados são praticamente idênticos independente do scaler
