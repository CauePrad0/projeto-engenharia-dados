# 🛒 Olist E-commerce Analytics | Data Engineering Pipeline

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apache-spark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00AADC?style=for-the-badge&logo=databricks&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

Este repositório contém o desenvolvimento de um pipeline de dados ponta a ponta (ETL/ELT) para analisar dados reais do e-commerce brasileiro **Olist**. O projeto foi construído utilizando processamento distribuído com **Apache Spark** e estruturado no formato **Arquitetura Medalhão** (Bronze, Silver e Gold).

## 🏗️ Arquitetura do Projeto

O fluxo de dados foi desenhado para garantir qualidade, governança e alta performance para o time de Business Intelligence (BI) e Diretoria.

* **🥉 Camada Bronze (Ingestão):** Leitura dos dados brutos (CSV/JSON) provenientes da API e bancos de dados originais. Armazenamento em formato Delta mantendo a fidelidade histórica e rastreabilidade (`timestamp_ingestion`).
* **🥈 Camada Silver (Limpeza e Tratamento):** Higienização profunda dos dados. Aplicação de deduplicação sênior via *Window Functions*, tratamento de nulos, tipagem estrita, preenchimento contínuo de cotações financeiras (*Forward Fill*) e tradução de dicionários de dados. 
* **🥇 Camada Gold (Data Marts e Negócio):** Modelagem dimensional e cruzamentos focados em responder perguntas de negócio. Tabelas finais agregadas contendo métricas de faturamento em múltiplas moedas (BRL/USD), Ticket Médio, rankings comerciais e cruzamento de satisfação de clientes (NPS).

## 🚀 Principais Desafios Técnicos Resolvidos

- **Deduplicação Inteligente:** Uso de `Window Functions (row_number)` para manter a versão mais recente de registros atualizados (SCD Tipo 1).
- **Tratamento de Séries Temporais:** Criação de calendários contínuos e preenchimento de cotações de dólar em finais de semana com `F.last(ignorenulls=True)`.
- **Agregações Condicionais:** Cálculo de avaliações positivas/negativas dentro do próprio agrupamento utilizando `F.when()`.
- **Otimização Física de Disco:** Uso massivo de `OPTIMIZE` e `ZORDER` no Delta Lake para garantir que as queries da camada Gold ocorram em milissegundos.
- **Schema Evolution:** Orquestração preparada para suportar mudanças de tipagem na origem de forma tolerante (`overwriteSchema = True`).

## ⚙️ Orquestração (Databricks Workflows)

Todo o pipeline foi automatizado e encapsulado em um **Job de Orquestração** no Databricks, garantindo a dependência lógica entre as camadas (Bronze -> Silver -> Gold).

![image alt](https://github.com/CauePrad0/projeto-engenharia-dados/blob/469cf77d1dedcb2964cf3947b358da5c00eb9df4/Captura%20de%20Tela%202026-04-07%20%C3%A0s%2015.03.58.png)


## 📂 Como navegar neste repositório
- `0_preparo.ipyb`: Notebook focado em criar o catalogo e as Schemes antes da Bronze
- `1_bronze_layer.ipynb`: Notebook focado na ingestão e salvamento bruto (Append).
- `2_silver_layer.ipynb`: Notebook principal de transformações lógicas e limpezas.
- `3_gold_layer.ipynb`: Notebook de agregações, regras de negócio e geração de relatórios analíticos (`display()`).
- `job_olist_pipeline.yaml`: Exportação da infraestrutura as code (IaC) da pipeline automatizada.

---
*projeto de portfólio para Engenharia de Dados.*
