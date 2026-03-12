# 📡 Predição de Evasão de Clientes (Churn) - Telecom X

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)

## 📖 Sobre o Projeto
Este projeto apresenta uma solução analítica e preditiva completa para o problema de **Churn** (evasão de clientes) da empresa fictícia Telecom X. O objetivo foi entender os motivos pelos quais os clientes cancelam seus serviços e construir modelos de Machine Learning para antecipar essas saídas, permitindo ações proativas da equipe de retenção.

O projeto foi dividido em duas grandes fases:
1. **Fase 1: ETL e Análise Exploratória (EDA):** Extração de dados aninhados via JSON, limpeza, tratamento e identificação de padrões de evasão.
2. **Fase 2: Modelagem Preditiva:** Pré-processamento avançado, normalização, treinamento de modelos de classificação e extração de insights estratégicos.

---

## 🛠️ Tecnologias e Ferramentas
* **Linguagem:** Python 3.13.2
* **Ambiente:** VS Code (Jupyter Notebook)
* **Manipulação de Dados:** Pandas, NumPy
* **Visualização:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (Logistic Regression, Random Forest, StandardScaler, Train-Test Split)

---

## 📊 Fase 1: Descobertas da Análise Exploratória
Na primeira etapa, os dados foram consumidos, limpos (tratamento de vazios, conversão de tipos `object` para numéricos) e analisados visualmente. Descobrimos que:
* Cancelamentos ocorrem massivamente nos primeiros meses.
* Clientes com contratos "mês a mês" e que pagam via "cheque eletrônico" evadem mais.
* O serviço premium de Fibra Óptica possui uma alta taxa de rejeição.

---

## 🤖 Fase 2: Inteligência Preditiva e Machine Learning
Preparamos os dados convertendo texto em números (*One-Hot Encoding*) e aplicando normalização (*Standard Scaling*). Dois algoritmos foram testados para identificar possíveis cancelamentos.

### Comparativo de Performance
| Modelo | Acurácia | Recall (Foco no Churn) |
| :--- | :---: | :---: |
| **Regressão Logística** | **~79%** | **> 50%** |
| Random Forest | ~78% | ~45% |

**Decisão Técnica:** Optamos pela **Regressão Logística** como modelo principal. Para o negócio da Telecom X, o *Recall* é a métrica mais valiosa, pois indica a capacidade do modelo de identificar os clientes em risco de evasão real. O modelo linear demonstrou maior sensibilidade para essa tarefa.

---

## 💡 Insights e Recomendações Estratégicas
Com base nos coeficientes matemáticos da Regressão Logística e na importância de atributos do Random Forest, geramos as seguintes recomendações para o negócio:

1. **Retenção Inicial:** Clientes novos (baixo `tenure`) correm alto risco. Sugere-se a criação de um forte programa de boas-vindas e *Customer Success* nos primeiros 3 a 6 meses.
2. **Migração de Contratos:** Os contratos de 1 a 2 anos atuam como escudos de retenção (maior coeficiente negativo do modelo). Deve-se oferecer incentivos financeiros para clientes "mês a mês" migrarem de plano.
3. **Auditoria na Fibra Óptica:** A adesão à Fibra Óptica apareceu como um forte preditor positivo para evasão. É urgente investigar a qualidade técnica deste serviço e a percepção de custo-benefício pelo usuário.

---

## 👨‍💻 Autor

Projeto desenvolvido e estruturado por **Gustavo Gabriel**.