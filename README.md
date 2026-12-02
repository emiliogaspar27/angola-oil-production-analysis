# Análise da Produção Petrolífera de Angola

## Sobre o Projecto

Este projecto tem como finalidade analisar a evolução histórica da produção petrolífera de Angola, recorrendo a dados públicos disponibilizados pela **U.S. Energy Information Administration (EIA)** através da sua API.

A solução combina a extracção de dados, transformação com Power Query, modelação de dados e visualização interactiva no Power BI Desktop.

O foco está na construção de um processo estruturado de preparação e análise dos dados, permitindo acompanhar indicadores de produção e identificar tendências ao longo do tempo.

## Objectivos

- Obter dados históricos de produção petrolífera de Angola através da EIA API.
- Automatizar as etapas de limpeza e transformação dos dados.
- Estruturar os dados para análise temporal.
- Desenvolver indicadores utilizando DAX.
- Construir um dashboard interactivo para análise da produção.

## Fonte dos Dados

| Característica | Descrição |
|---|---|
| Fonte | U.S. Energy Information Administration (EIA) |
| API | EIA Open Data API |
| País | Angola |
| Produto | Crude Oil Including Lease Condensate |
| Actividade | Production |
| Frequência | Mensal |
| Período | Janeiro de 1973 a Julho de 2026 |
| Unidade | TBPD (Thousand Barrels Per Day) |

Fonte: [EIA Open Data](https://www.eia.gov/opendata/)

## Disponibilização dos Ficheiros e Segurança

Durante o desenvolvimento, a API da EIA foi utilizada para obter os dados históricos de produção petrolífera de Angola.

No entanto, por questões de segurança e para evitar a exposição de credenciais, os ficheiros disponibilizados neste repositório utilizam uma versão estática dos dados, previamente extraídos e tratados.

O ficheiro Excel contém os dados preparados, sem ligação activa à API ou armazenamento de chaves de acesso. O relatório Power BI também utiliza este ficheiro Excel como fonte de dados, não dependendo directamente da API.

Esta abordagem permite disponibilizar os resultados do projecto sem expor credenciais de acesso.

## Ferramentas e Tecnologias

- **Microsoft Excel:** importação e preparação inicial dos dados.
- **Power Query:** extracção, limpeza e transformação dos dados (ETL).
- **Power BI Desktop:** modelação, análise e visualização.
- **DAX:** criação de medidas e indicadores analíticos.
- **EIA API:** obtenção dos dados históricos.

## Processo de Desenvolvimento

### 1. Data Extraction

Obtenção dos dados históricos de produção petrolífera de Angola através da API da EIA, com frequência mensal.

### 2. Data Cleaning

Filtragem dos registos para manter os valores expressos em TBPD, eliminando registos correspondentes a unidades de medida diferentes.

### 3. Data Transformation

Conversão dos períodos em datas, tratamento dos tipos de dados e organização da estrutura utilizada na análise.

### 4. Data Modelling

Criação de uma tabela calendário e estabelecimento do relacionamento entre a dimensão temporal e a tabela de dados.

### 5. DAX Measures

Desenvolvimento de medidas para calcular a produção média, máxima, mínima e a variação percentual anual.

### 6. Data Visualization

Construção de um dashboard interactivo no Power BI Desktop para apresentar os principais indicadores e tendências da produção petrolífera.

## Indicadores e Análises

O dashboard apresenta:

- Produção média (TBPD).
- Produção máxima (TBPD).
- Produção mínima (TBPD).
- Evolução histórica da produção.
- Variação percentual anual (Year-over-Year).
- Top 5 anos com maior produção média.

## Pré-visualização

![Dashboard de Análise da Produção Petrolífera](imagens/dashboard-preview.png)

## Considerações Metodológicas

Os dados são expressos em TBPD, ou seja, milhares de barris por dia. Estes valores representam uma taxa média diária de produção e não o volume total produzido durante cada mês.

Por essa razão, são utilizados indicadores de média, máximo, mínimo e evolução temporal, em vez de somar directamente os valores mensais.

O ano de 2026 é considerado um período incompleto, uma vez que os dados disponíveis neste conjunto terminam em Julho. Por isso, é excluído das comparações anuais que exigem períodos completos.

## Estrutura do Repositório

```text
angola-oil-production-analysis/
│
├── README.md
├── data/
│   └── eia_angola_oil_production.xlsx
├── power-bi/
│   └── angola_oil_production_dashboard_public.pbix
├── imagens/
│   └── dashboard-preview.png
├── docs/
└── .gitignore
```

## Estado do Projecto

**Concluído:** preparação dos dados, modelação e desenvolvimento do dashboard.

**Em documentação:** organização dos ficheiros e registo da metodologia utilizada.

## Autor

**Emílio Gaspar**

Data Analyst | Python | Excel | SQL | Power BI

GitHub: [github.com/emiliogaspar27](https://github.com/emiliogaspar27)

---

*Projecto desenvolvido para fins de aprendizagem, análise de dados e construção de portfólio. Os dados utilizados são provenientes da EIA e não representam uma publicação oficial de qualquer entidade angolana.*