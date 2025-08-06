# Análise Preditiva de Churn de Clientes em Telecom

## 1\. Visão Geral e Objetivo

Este projeto apresenta uma análise completa sobre a evasão de clientes (Churn) em uma empresa de telecomunicações. O objetivo principal é **construir um modelo de Machine Learning capaz de prever com alta precisão quais clientes estão em risco de cancelar seus serviços**.

Além da predição, a análise se aprofunda na identificação dos **principais fatores (drivers)** que influenciam o churn, permitindo que a empresa desenvolva estratégias de retenção proativas e baseadas em dados.

## 2\. Metodologia e Processo de Análise

O projeto foi desenvolvido seguindo um fluxo de trabalho estruturado de Ciência de Dados, desde a preparação dos dados até a interpretação dos modelos.

### Preparação e Limpeza dos Dados

O processo de preparação dos dados foi uma etapa fundamental e incluiu:

  * **Estruturação:** O arquivo de dados original, em formato JSON aninhado, foi normalizado e transformado em um único DataFrame tabular para facilitar a análise.
  * **Classificação e Codificação de Variáveis:**
      * **Variáveis Categóricas:** Foram convertidas para formato numérico. Variáveis binárias (ex: `Partner`, `Dependents`) foram mapeadas para `0` e `1`. Variáveis com múltiplas categorias (ex: `Contract`, `PaymentMethod`) foram tratadas com a técnica de **One-Hot Encoding**.
      * **Variáveis Numéricas:** Colunas como `customer_tenure`, `account_Charges.Monthly` e `account_Charges.Total` foram identificadas e mantidas em seu formato numérico para análise.
  * **Tratamento de Desbalanceamento:** O conjunto de dados original era desbalanceado (73% "Não Churn" vs. 27% "Churn"). Para evitar que o modelo ficasse enviesado, a técnica **SMOTE (Synthetic Minority Over-sampling Technique)** foi aplicada **apenas no conjunto de treino**, criando uma distribuição perfeitamente balanceada (50/50).
  * **Padronização (Scaling):** As variáveis numéricas foram padronizadas usando o **StandardScaler**. Isso garante que todas as variáveis contribuam de forma justa para os modelos sensíveis à escala, como a Regressão Logística.
  * **Divisão em Treino e Teste:** O conjunto de dados foi dividido em 80% para treino e 20% para teste, utilizando a **estratificação** (`stratify=y`) para garantir que a proporção de churn fosse a mesma em ambos os conjuntos.

### Modelagem e Justificativas

Foram treinados e avaliados dois modelos distintos para uma análise comparativa:

1.  **Regressão Logística:** Um modelo linear, rápido e altamente interpretável.
2.  **Random Forest:** Um modelo de conjunto (ensemble) robusto e poderoso, capaz de capturar relações complexas e não-lineares.

A escolha final recaiu sobre a **Regressão Logística**. Embora o Random Forest tenha obtido uma acurácia ligeiramente maior, a Regressão Logística foi **31% superior na métrica de Recall (67.1%)**. Em um problema de negócio como este, maximizar o Recall é crucial, pois significa identificar o maior número possível de clientes que realmente iriam cancelar, permitindo uma ação de retenção eficaz.

### Análise Exploratória (EDA) - Principais Gráficos e Insights

Durante a análise, foram geradas diversas visualizações para entender o comportamento dos dados. Um dos insights mais claros veio da análise do **Tempo de Contrato (Tenure)**:

*(Exemplo de Insight de Gráfico)*
O **Boxplot de Tempo de Contrato por Churn** demonstrou visualmente que clientes que cancelam (`Churn = 1`) têm uma mediana de tempo de contrato drasticamente menor do que os clientes que permanecem. Isso confirma que o risco de evasão é muito maior no início da jornada do cliente.
  \#\# 3. Como Executar o Projeto

Para replicar esta análise e executar o notebook, siga os passos abaixo.

### Pré-requisitos

Certifique-se de que você tem Python 3.x instalado. As principais bibliotecas utilizadas neste projeto são:

  * pandas
  * numpy
  * matplotlib
  * seaborn
  * scikit-learn
  * imblearn (para o SMOTE)

### Instalação

Você pode instalar todas as dependências necessárias com um único comando pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
```

### Execução

1.  Clone este repositório ou baixe o arquivo de notebook (`seu_notebook.ipynb`).
2.  Abra o notebook em um ambiente como Jupyter Notebook, Jupyter Lab ou Google Colab.
3.  Execute as células na ordem em que aparecem.

O carregamento dos dados é feito automaticamente a partir de uma URL pública, portanto, **não é necessário baixar nenhum arquivo de dados localmente**. O notebook está configurado para ser totalmente autocontido e reprodutível.