# Customer Segmentation with Clustering

## Overview

Este projeto tem como objetivo realizar a segmentação de clientes de um supermercado utilizando técnicas de **Aprendizado Não Supervisionado**, mais especificamente **Clustering**.  

A proposta principal foi entender, na prática, o impacto de diferentes etapas do processo de Data Science — desde a análise exploratória até o pré-processamento e redução de dimensionalidade — nos resultados do modelo.

---

## Objetivos

- Explorar e compreender os dados de clientes
- Aplicar algoritmos de clustering para segmentação
- Avaliar o impacto do pré-processamento nos resultados
- Testar redução de dimensionalidade com PCA
- Visualizar e interpretar os clusters gerados

---

## Dataset

O dataset utilizado contém informações de clientes de um supermercado, incluindo:

- **Gênero** (variável categórica)
- **Idade**
- **Renda Anual (k$)**
- **Score de Gastos (1–100)**

---

## Etapas do Projeto

### 1. Análise Exploratória de Dados (EDA)

Foi realizada uma análise exploratória completa utilizando:

- `pandas`
- `matplotlib`
- `seaborn`

Além disso, foi utilizado o:

- `pandas-profiling` (`ProfileReport`) para gerar um relatório automatizado

Principais insights:
- Identificação de 1 variável categórica (Gênero)
- Identificação de 3 variáveis numéricas
- Análise de distribuição, correlação e possíveis padrões

---

### 2. Modelagem Inicial (Sem Pré-processamento)

Para fins didáticos, o modelo de clustering foi inicialmente treinado **sem pré-processamento**.

Objetivo:
- Entender como os dados "brutos" impactam o resultado do modelo

Observações:
- Diferenças de escala entre variáveis influenciam fortemente os clusters
- Resultados menos consistentes e interpretáveis

---

### 3. Pré-processamento com Pipeline

Foi criado um pipeline utilizando o `scikit-learn`, incluindo:

- **Tratamento de variáveis categóricas**
- **Padronização/normalização das variáveis numéricas**

Benefícios observados:
- Melhor separação dos clusters
- Resultados mais consistentes
- Redução de viés causado por escala

---

### 4. Clustering

Foi aplicado algoritmo de clustering (ex: K-Means) para segmentação dos clientes.

Resultados:
- Identificação de diferentes perfis de clientes
- Agrupamentos baseados em comportamento de consumo e renda

---

### 5. Redução de Dimensionalidade com PCA

Foi adicionada uma etapa extra no pipeline:

- **PCA (Principal Component Analysis)**

Objetivo:
- Reduzir dimensionalidade
- Facilitar visualização dos clusters em 2D/3D
- Verificar se há perda significativa de informação

Resultados:
- Boa separação visual dos clusters
- Manutenção da eficiência do modelo
- Melhor interpretação gráfica

---

## Tecnologias Utilizadas

- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- pandas-profiling

---

## Principais Aprendizados

- O pré-processamento é **fundamental** em modelos de clustering
- Diferenças de escala podem distorcer completamente os resultados
- Pipelines ajudam a organizar e padronizar o fluxo de trabalho
- PCA é uma ferramenta poderosa para visualização e análise
- A interpretação dos clusters é tão importante quanto o modelo em si

---

## Possíveis Melhorias

- Testar outros algoritmos de clustering (DBSCAN, Hierarchical Clustering)
- Criar dashboard interativo (ex: Power BI ou Streamlit)
- Aplicar o modelo em dados reais de negócio

---

## Conclusão

Este projeto demonstrou, de forma prática, como cada etapa do processo de Data Science impacta diretamente o resultado final.  

A comparação entre modelos com e sem pré-processamento evidenciou a importância de preparar corretamente os dados. Já o uso do PCA trouxe ganhos relevantes na visualização e interpretação dos clusters.

---

## Autor

Projeto desenvolvido por Caio Toscano com foco em aplicações práticas e aprendizado contínuo.

---