\# Pipeline ETL — Cotação do Dólar (Banco Central)



\## Sobre o projeto

Pipeline ETL automatizado que extrai cotações do dólar da API oficial

do Banco Central do Brasil, transforma e armazena em banco de dados

SQLite local. Cobre o período de 2023 a 2024 com 373 registros.



\## Como funciona

\- Extract: requisição à API PTAX do Banco Central

\- Transform: limpeza, conversão de datas e cálculo de spread

\- Load: armazenamento em banco SQLite com controle de duplicatas



\## Perguntas respondidas

\- Como evoluiu o dólar entre 2023 e 2024?

\- Qual foi o mês com dólar mais alto e mais baixo?

\- Como variou o spread entre compra e venda ao longo do tempo?



\## Principais insights

\- Dólar mais alto: R$ 5,5589

\- Dólar mais baixo: R$ 4,7202

\- Média do período: R$ 5,02

\- Tendência de alta a partir de março de 2024



\## Stack

Python · Pandas · Requests · SQLite · Matplotlib · Seaborn



\## Como reproduzir

1\. Instale as dependências: pip install -r requirements.txt

2\. Execute o notebook: notebooks/03\_etl\_pipeline.ipynb

3\. Os dados são buscados automaticamente da API do Banco Central

