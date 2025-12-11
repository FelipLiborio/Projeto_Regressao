# 📊 Projeto de Modelagem Estatística: Fatores de Desempenho Estudantil

**Autores:** Felipe Libório, João Ricardo  

---

## 📖 Descrição do Projeto

Utilizamos um dataset com dados demográficos, sociais e acadêmicos de aproximadamente 6.600 estudantes para investigar os fatores que mais influenciam as notas finais.

### Principais Descobertas

- **Frequência (`Attendance`)** e **Horas de Estudo (`Hours_Studied`)** são os maiores preditores de sucesso (correlações de 0.58 e 0.45, respectivamente).
- Fatores socioeconômicos como **Renda Familiar** têm impacto menor do que o esperado (correlação 0.09).
- O modelo de **Regressão Linear Múltipla** explica 64% da variação nas notas (R² = 0.64, RMSE = 1.69).
- A **Regressão Logística** supera o Naive Bayes na classificação de aprovação, com 92.4% de acurácia e AUC-ROC de 0.959.

---

## 📂 Organização do Repositório

```
Projeto_Regressao/
│
├── data/
│   └── StudentPerformanceFactors.csv    # Dataset original
│
├── src/
│   └── analise.ipynb                    # Notebook principal com análises e modelos
│
├── requirements.txt                      # Dependências do projeto
├── README.md                             # Este arquivo
└── .gitignore                            # Arquivos ignorados pelo Git
```

---

## 🗂️ Dataset

**Fonte:** [Student Performance Factors - Kaggle](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors)  
**Descrição:** Dataset contendo 6.607 registros com 20 variáveis relacionadas ao desempenho estudantil.

---

## 🛠️ Instalação e Execução

### Pré-requisitos

- **Python 3.8+**
- **Jupyter Notebook**

### Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/FelipLiborio/Projeto_Regressao.git
   cd Projeto_Regressao
   ```

2. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Baixe o dataset:**
   - Acesse o [link do Kaggle](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors)
   - Baixe o arquivo `StudentPerformanceFactors.csv`
   - Coloque o arquivo na pasta `data/`

4. **Execute o notebook:**
   ```bash
   jupyter notebook src/analise.ipynb
   ```
   Ou abra o arquivo `src/analise.ipynb` no **VS Code**.

5. **Execute as células sequencialmente:**

---

## 📊 Ferramentas e Bibliotecas

- **pandas:** Manipulação e análise de dados
- **matplotlib & seaborn:** Visualização de dados
- **statsmodels:** Regressão com interpretação estatística (coeficientes, p-valores)
- **scikit-learn:** Algoritmos de Machine Learning, métricas e validação
- **pycaret:** Comparação automática de modelos (opcional, para otimização)

---

## 📝 Estrutura do Notebook

O arquivo `src/analise.ipynb` está organizado nas seguintes seções:

1. **Introdução e Objetivos**
2. **Coleta e Preparação dos Dados**
   - Carregamento, inspeção, tratamento de nulos
3. **Análise Exploratória de Dados (EDA)**
   - Limpeza, Encoding, Correlações, Visualizações
4. **Modelagem: Regressão Linear**
   - Simples, Múltipla, Baseline
5. **Regressão Polinomial**
   - Teste de relações não-lineares
6. **Modelagem: Classificação**
   - Naive Bayes, Regressão Logística, Curva ROC
7. **Otimização de Modelos**
   - Validação Cruzada

---

