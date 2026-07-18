# Projeto Final - Análise de Dados de Transparência Pública - Gabriel Nunes Da Rosa T1 

# Sobre o projeto

Este projeto consiste na criação de um pipeline de ETL para tratamento e análise de dados públicos de transparência.

O objetivo foi transformar dados brutos em informações estruturadas, permitindo analisar gastos relacionados a viagens, pagamentos, órgãos responsáveis e utilização de recursos públicos.

O projeto foi desenvolvido utilizando Python, SQL e PostgreSQL, seguindo uma organização em camadas de dados:

- Raw: dados originais extraídos da fonte;
- Silver: dados tratados e padronizados;
- Gold: dados preparados para análises e geração de indicadores.

---

# Problema

Dados públicos geralmente possuem grande volume e precisam passar por processos de limpeza e organização antes de serem utilizados em análises.

Este projeto busca solucionar problemas como:

- Dados inconsistentes;
- Valores e datas em formatos diferentes;
- Necessidade de padronização;
- Dificuldade para gerar informações estratégicas.

A partir do tratamento dos dados, foi possível criar análises sobre gastos, destinos, transportes e órgãos envolvidos.

---

# Tecnologias utilizadas

- Python
- SQL
- PostgreSQL
- Pandas
- Matplotlib
- Jupyter Notebook
- Git e GitHub

---

# Estrutura do projeto

```
Projeto_Final_transparencia
│
├── src
│   ├── banco.py
│   ├── config.py
│   ├── 1_extrair.py
│   └── 2_transformar.py
│
├── sql
│   └── 0_criar_banco.sql
│
├── notebooks
│   └── 3_analise.ipynb
│
├── images
│
├── requirements.txt
├── .env.example
└── README.md
```

# Processo ETL

# Extração

Os dados foram coletados e carregados inicialmente em tabelas Raw, mantendo os dados originais para controle e rastreabilidade.

# Transformação

Foi realizado o tratamento dos dados, incluindo:

- Conversão de tipos;
- Padronização de datas;
- Tratamento de valores monetários;
- Remoção de inconsistências;
- Criação das tabelas Silver.

# Análise

Na camada Gold foram desenvolvidas consultas SQL para responder perguntas de negócio e gerar gráficos, como:

- Órgãos com maiores custos;
- Destinos com maiores valores médios;
- Meios de transporte mais utilizados;
- Distribuição dos pagamentos realizados.

# Resultados

As análises permitiram identificar padrões de gastos públicos e facilitar a interpretação dos dados através de tabelas e gráficos.

A organização do pipeline possibilitou transformar uma base extensa e pouco estruturada em informações mais claras para análise.

# Como executar

Clone o repositório:

```bash
git clone https://github.com/GabrielNunesndr/Projeto_Final_transparencia.git
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Configure as informações do banco PostgreSQL no arquivo `.env`.

Execute os arquivos seguindo a ordem:

1. `sql/0_criar_banco.sql`
2. `src/1_extrair.py`
3. `src/2_transformar.py`
4. `notebooks/3_analise.ipynb`

# Melhorias futuras

Algumas melhorias que podem ser aplicadas:

- Automatização do pipeline com ferramentas como Airflow;
- Criação de dashboards interativos;
- Implementação de testes automatizados;
- Containerização utilizando Docker;
- Monitoramento das etapas do ETL.

# Conclusão

O projeto permitiu aplicar conceitos de Engenharia de Dados e Análise de Dados, passando por todas as etapas de um fluxo ETL: extração, tratamento, armazenamento e análise.

A solução demonstra como dados públicos podem ser organizados e transformados em informações úteis para apoiar análises e tomada de decisão.