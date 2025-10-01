# Análise Exploratória e Pré-processamento do Dataset Palmer Penguins

Integrantes:
- **Gabriel Kirchmann Kondach**
- **Lucas Leuck de Oliveira** 

---

## 💻 Sobre o Exercício
Este repositório contém o código Python para a Análise Exploratória de Dados (EDA) e as etapas iniciais de pré-processamento do famoso **Dataset Palmer Penguins**. O dataset é frequentemente usado como alternativa ao Iris para tarefas de classificação e é excelente para praticar manipulação de dados e engenharia de features.

O trabalho foi desenvolvido em um Jupyter notebook.

---

## 📊 Objetivo

O principal objetivo desta análise é:

1.  **Identificar e categorizar** as features disponíveis (numéricas vs. categóricas).
2.  **Tratar e quantificar** de forma robusta os valores faltantes (NaN, 'NA', espaços vazios).
3.  **Analisar o balanceamento** da variável *target* (`Species`).

---

## 🛠️ Tecnologias Utilizadas

* **Python**
* **Jupyter Notebook**
* **Pandas** (para manipulação e limpeza de dados)
* **NumPy** (para manipulação de valores NaN)

---

## 📁 Estrutura do Repositório
.
- ├── penguins.csv                 # Conjunto de dados original
- ├── T1.ipynb                     # O notebook com toda a análise e código
- ├──Aula 13 - Exercício Prático   # PDF da tarefa
- └── README.md                    # Este arquivo

---

# 🚀 Como Executar

Para rodar esta análise em sua máquina:

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/SEU_USUARIO/analise-dados-penguins.git](https://github.com/SEU_USUARIO/analise-dados-penguins.git)
    cd analise-dados-penguins
    ```
2.  **Crie e ative um ambiente virtual** (opcional, mas recomendado):
    ```bash
    python -m venv venv
    source venv/bin/activate  # No Windows use: venv\Scripts\activate
    ```
3.  **Instale as dependências:**
    ```bash
    pip install pandas numpy jupyter
    ```
4.  **Inicie o Jupyter Notebook** e abra o arquivo `T1.ipynb`:
    ```bash
    jupyter notebook
    ```

---

## 🔍 Principais Insights

A análise focou em garantir a limpeza completa dos dados, identificando os seguintes pontos críticos:

* **Identificação de Nulos Robusta:** Foi implementado um tratamento de dados faltantes que considera não apenas `NaN`, mas também *strings* como **'NA'** e campos com **espaços em branco** (` `), garantindo uma contagem precisa, como os **11 valores faltantes** na feature `Sex`.
* **Desbalanceamento de Classes:** A variável target (`Species`) demonstrou um certo **desbalanceamento**, sendo a espécie *Adelie Penguin* a majoritária no dataset.
* **Separação Geográfica (Island):** O dataset apresenta uma forte segregação geográfica: as espécies Gentoo e Chinstrap estão isoladas em ilhas específicas, fazendo com que a feature Island seja um preditor excepcionalmente poderoso da espécie.


