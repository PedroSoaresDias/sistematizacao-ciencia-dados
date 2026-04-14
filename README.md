# 🛒 Análise Preditiva de E-commerce: Brazilian Marketplaces (Olist)

Este projeto foi desenvolvido como parte da atividade de **Sistematização da disciplina de Ciência de Dados II**. O objetivo é aplicar o ciclo de vida completo de um projeto de ciência de dados, desde a coleta e integração até a análise exploratória e segmentação (clusterização).

---

## 🚀 Como Executar o Projeto

Você pode visualizar e executar este projeto de duas formas:

### 1. Google Colab (Recomendado)
Para uma experiência interativa e sem necessidade de configuração local, clique no botão abaixo:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PedroSoaresDias/sistematizacao-ciencia-dados/blob/main/sistematizacao-PedroSoaresDias.ipynb)

> **Nota:** O notebook está configurado para clonar automaticamente os datasets deste repositório quando executado no ambiente Colab.

### 2. Execução Local
1. Clone este repositório:
   ```bash
   git clone https://github.com/PedroSoaresDias/sistematizacao-ciencia-dados.git
   ```

2. Certifique-se de ter as bibliotecas instaladas:
  ```bash
  pip install pandas numpy matplotlib seaborn
  ```

3. Abra o arquivo **sistematizacao-PedroSoaresDias.ipynb** em seu editor (VS Code ou Jupyter Notebook).

## 📊 Etapas do Projeto

**1. Data Wrangling**
- Integração de múltiplas bases: **orders**, **order_items** e **products**.
- Criação de um dataset unificado mantendo a integridade referencial.

**2. Limpeza e Pré-processamento**
- Conversão de colunas temporais para o formato **datetime**.
- Tratamento de valores nulos em categorias de produtos (rotulagem como 'outros').
- Remoção de registros duplicados.

**3. Análise Exploratória (EDA)**
- **Sazonalidade:** Análise do faturamento mensal e impacto de eventos como a Black Friday.
- **Performance por Categoria:** Identificação dos nichos mais rentáveis.
- **Logística:** Estudo da correlação entre peso do produto e custo de frete.

**4. Segmentação (Bônus)**
- Aplicação de clusterização por **Ticket Médio**, classificando categorias em segmentos Econômico, Intermediário e Premium.

## 🛠️ Tecnologias Utilizadas
- **Python 3.x**
- **Pandas:** Manipulação de dados.
- **Matplotlib & Seaborn:** Visualização de dados.
- **Google Colab:** Ambiente de desenvolvimento.
