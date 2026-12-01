# 📊 Pesquisa Salarial

[![Streamlit App](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)](https://pesquisa-salarial.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.3.3%2B-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-5.x-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/)
[![License](https://img.shields.io/badge/Licen%C3%A7a-Consulte%20o%20autor-lightgrey)](#-licença)

Dashboard interativo para análise e exploração de dados de pesquisa salarial, desenvolvido com **Python**, **Streamlit**, **Pandas** e **Plotly**.

---

## 📌 Sobre o projeto

O **Pesquisa Salarial** é uma aplicação de análise de dados que transforma informações de remuneração em visualizações interativas, permitindo explorar padrões por cargo, senioridade, região, área de atuação e outras dimensões presentes na base de dados.

O projeto foi construído com foco em:

- **Análise exploratória de dados (EDA)** de forma acessível;
- **Visualizações interativas** para facilitar a interpretação;
- **Deploy público** via Streamlit Community Cloud;
- **Código organizado** para reutilização e evolução.

---

## 🚀 Demonstração

A aplicação está disponível publicamente em:

👉 **[https://pesquisa-salarial.streamlit.app/](https://pesquisa-salarial.streamlit.app/)**

## ✨ Funcionalidades

- Exploração interativa da base de dados de salários;
- Filtros dinâmicos para segmentação das análises;
- Visualizações gráficas com Plotly;
- Análise comparativa de remuneração por diferentes critérios;
- Interface responsiva e amigável com Streamlit;
- Estrutura preparada para deploy no Streamlit Community Cloud.

> As funcionalidades podem variar conforme a versão atual da base de dados e dos filtros disponíveis no dashboard.

---

## 🛠 Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| **Python 3.12+** | Linguagem principal |
| **Streamlit** | Interface web e deploy |
| **Pandas** | Manipulação e análise de dados |
| **Plotly** | Visualizações interativas |
| **NumPy** | Operações numéricas |
| **PyArrow** | Suporte a dados colunares |
| **uv / pip** | Gerenciamento de dependências |

---

## 📂 Estrutura do projeto

```text
analise_salarial/
├── dashboard_alura/
│   └── app.py              # Aplicação principal Streamlit
├── requirements.txt        # Dependências do projeto
└── README.md               # Documentação
