# miniguia-estudos-notebooklm-bi-cloud
Caderno Temático sobre BI, Modelagem Dimensional e GCP utilizando NotebookLM para o desafio da DIO

# 📚 Miniguia de Estudos: BI, Modelagem Dimensional e Cloud Computing (GCP)
> Projeto prático desenvolvido para o desafio da **Digital Innovation One (DIO)**, explorando o **NotebookLM** como ferramenta de aprendizagem ativa, curadoria de conhecimento e engenharia de prompts.

---

## 🎯 Contexto e Objetivos

Este repositório consolida um Caderno Temático focado nos fundamentos de **Business Intelligence (BI), modelagem de dados e arquitetura analítica na nuvem (Google Cloud Platform)**.

### Objetivos de Aprendizado:
* Compreender os conceitos essenciais de modelagem dimensional (**Star Schema vs. Snowflake**).
* Entender a arquitetura de Data Warehouse gerenciado em nuvem (**Google BigQuery**) e a mudança do paradigma ETL para **ELT**.
* Mapear as boas práticas para integrar o **Power BI** a bases de dados na nuvem GCP.
* Exercitar técnicas de **Engenharia de Prompts** e curadoria crítica de conteúdo usando a IA do NotebookLM.

---

## 📂 Curadoria de Fontes

Para alimentar o caderno no **NotebookLM**, foram selecionadas as seguintes fontes públicas e documentações oficiais:

1. 🌐 **Microsoft Learn:** [*Entendendo o Esquema em Estrela (Star Schema) e sua Importância para o Power BI*](https://learn.microsoft.com/pt-br/power-bi/guidance/star-schema) — *Conceitos de modelagem dimensional, tabelas Fato e Dimensão.*
2. 🌐 **Google Cloud Documentation:** [*Visão Geral do Google BigQuery*](https://cloud.google.com/bigquery/docs/introduction?hl=pt-br) — *Fundamentos de Data Warehouse serverless e processamento de consultas.*
3. 🌐 **Google Cloud Discover:** [*O que é ELT (Extrair, Carregar e Transformar)?*](https://cloud.google.com/discover/what-is-elt?hl=pt-BR) — *Evolução do pipeline tradicional de integração de dados.*
4. 🌐 **Microsoft Learn / Power Query:** [*Conector do Google BigQuery no Power BI*](https://learn.microsoft.com/pt-br/power-query/connectors/google-bigquery) — *Integração prática e modos de conexão (Import vs. DirectQuery).*

---

## 🧪 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Abaixo estão registradas as interações e os refinos de prompts aplicados durante a exploração no NotebookLM:

### Teste 1: Comparativo de Modelagem Dimensional
* **Prompt Inicial (Genérico):** `"Qual a diferença entre Star Schema e Snowflake?"`
* **Dificuldade / Cicatriz:** A IA trouxe uma resposta conceitual correta, porém contínua em texto, dificultando a leitura rápida e sem focar no contexto prático do Power BI.
* **Prompt Refinado:** `"Com base nas fontes fornecidas, monte uma tabela comparativa entre Star Schema e Snowflake Schema, considerando: 1) Complexidade de junções, 2) Redundância/Normalização, 3) Performance no Power BI."`
* **Resultado:** Resposta estruturada em tabela limpa, destacando claramente que o Star Schema reduz junções e otimiza a engine do Power BI.

### Teste 2: Paradigma ETL vs. ELT em Nuvem
* **Prompt Refinado:** `"Explique por que as arquiteturas modernas em nuvem como o BigQuery preferem o modelo ELT em vez do ETL tradicional. Seja prático e sintetize em até 3 parágrafos."`
* **Resultado:** A IA destacou que a escalabilidade e o poder computacional do BigQuery tornam mais eficiente carregar dados brutos primeiro e transformá-los dentro do próprio DW (ELT), eliminando gargalos externos de processamento.

---

## 📘 Miniguia de Estudo (Entrega Final)

### 📌 Resumos Estruturados

1. **Modelagem Dimensional (Star Schema):**
   * **Tabela Fato:** Armazena métricas quantitativas e eventos de negócios (ex: vendas, transações, acessos). Contém chaves estrangeiras para as dimensões.
   * **Tabela Dimensão:** Armazena atributos descritivos do contexto dos negócios (ex: clientes, produtos, tempo, localização).
   * **Boas Práticas no Power BI:** Priorizar o esquema em estrela evita relacionamentos complexos, simplifica cálculos DAX e melhora significativamente a velocidade de atualização dos relatórios.

2. **Google BigQuery e o Paradigma ELT:**
   * **BigQuery:** Data Warehouse serverless altamente escalável que permite consultar petabytes de dados via SQL padrão.
   * **ETL vs ELT:** No ETL tradicional, a transformação ocorre em servidores intermediários antes da carga. No **ELT moderno**, os dados são carregados brutos diretamente na nuvem (BigQuery), aproveitando a capacidade massiva de processamento paralelo da GCP para realizar as transformações via SQL.

3. **Integração Power BI + BigQuery:**
   * **Modo Import:** Copia e armazena os dados na memória do Power BI. Garante alta performance de navegação, mas exige agendamento de atualizações.
   * **Modo DirectQuery:** Consulta diretamente o BigQuery em tempo real a cada interação do usuário no dashboard. Ideal para grandes volumes de dados que não cabem na memória local ou exigem sincronia instantânea.

---

### 📖 Glossário Essencial

* **Fato:** Registro de evento quantitativo ou transacional.
* **Dimensão:** Contexto qualitativo que descreve uma Fato.
* **Star Schema:** Modelo dimensional onde a tabela Fato se conecta diretamente a dimensões desnormalizadas.
* **Snowflake Schema:** Variação do Star Schema onde as dimensões são normalizadas em sub-dimensões.
* **Serverless:** Arquitetura em nuvem onde a infraestrutura de servidores é gerenciada automaticamente pelo provedor (ex: GCP).
* **ELT:** *Extract, Load, Transform* (Extrair, Carregar e Transformar).

---

### 🔄 Prompts Reutilizáveis para Revisões Futuras

* 📝 `Revisão Teórica:` *"Elabore 5 perguntas de múltipla escolha com gabarito comentado sobre os conceitos de Star Schema com base nas fontes carregadas."*
* 🛠️ `Aplicação Prática:` *"A partir dos documentos, liste um checklist com 5 passos para otimizar relatórios no Power BI conectados ao BigQuery."*
* 💡 `Explicativo Simples:` *"Explique para um iniciante o conceito de Data Warehouse e como ele se difere de um banco de dados relacional tradicional."*

---

## 🚀 Como Utilizar este Repositório

1. Abra o [NotebookLM](https://notebooklm.google.com/).
2. Crie um novo caderno e adicione os links listados na seção **Curadoria de Fontes**.
3. Utilize os **Prompts Reutilizáveis** listados acima para tirar dúvidas ou fazer sessões rápidas de revisão sobre BI e Cloud Computing!
