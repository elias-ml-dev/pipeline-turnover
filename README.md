# Pipeline Turnover

Projeto de portfólio voltado à Engenharia de Dados, Análise de Dados e Machine Learning, utilizando uma base de dados de turnover de funcionários de uma empresa de tecnologia.

## Objetivo

Desenvolver uma solução de dados de ponta a ponta, abrangendo a extração, transformação, validação e armazenamento dos dados, a geração de indicadores de negócio e a aplicação de modelos de Machine Learning.

O projeto tem como objetivo explorar, na prática, conceitos, ferramentas e arquiteturas utilizadas na área de dados.

## Status do Projeto

Em desenvolvimento — primeira versão do pipeline ETL implementada e testada.

| Etapa | Status |
|---|---|
| Análise exploratória inicial | Concluída |
| Extração dos dados | Concluída |
| Transformação dos dados | Concluída |
| Validações iniciais de qualidade | Concluída |
| Carga em CSV e MySQL | Concluída |
| Integração do ETL | Concluída |
| Melhorias de confiabilidade | Planejada |
| Arquitetura Medalhão | Planejada |
| Testes automatizados | Planejada |
| Docker e Docker Compose | Planejada |
| Apache Airflow | Planejada |
| Análise de Dados | Planejada |
| Machine Learning | Planejada |
| Dashboard | Planejada |

## Tecnologias

### Utilizadas

- Python
- Pandas
- SQL
- MySQL
- SQLAlchemy
- PyMySQL
- Python-dotenv
- Jupyter Notebook
- Git e GitHub

### Planejadas

- NumPy
- Matplotlib
- Seaborn
- Pytest
- Docker
- Docker Compose
- Apache Airflow
- Scikit-learn
- Power BI e/ou Streamlit

Tecnologias de cloud, como Azure e Databricks, poderão ser avaliadas em etapas futuras.

## Arquitetura Atual

O pipeline ETL é dividido em módulos Python, com responsabilidades independentes para extração, transformação e carregamento dos dados.

```mermaid
flowchart LR
    A[CSV original] --> B[Extract]
    B --> C[Transform]
    C --> D[Validações]
    D --> E[Load]
    E --> F[(MySQL)]
    E --> G[CSV processado]
```

O arquivo `main.py` é responsável por coordenar a execução das etapas.

## Arquitetura Medalhão — Planejada

O projeto será evoluído para uma versão simplificada da arquitetura Medalhão (Medallion Architecture), organizando os dados em três camadas de refinamento.

| Camada | Responsabilidade |
|---|---|
| Bronze | Armazenamento e preservação dos dados brutos |
| Silver | Dados limpos, padronizados e validados |
| Gold | Dados preparados para análises e indicadores de negócio |

```mermaid
flowchart TD
    A[Fonte de dados CSV] --> B[Bronze]
    B --> C[Limpeza e validação]
    C --> D[Silver]
    D --> E[Agregações e indicadores]
    E --> F[Gold]
    F --> G[Dashboard]
    D --> H[Pré-processamento para ML]
    H --> I[Treinamento e avaliação]
```

Inicialmente, essa arquitetura será implementada utilizando Python, Pandas e MySQL, sem depender de serviços em nuvem.

## Estrutura Atual do Projeto

```text
pipeline-turnover/
│
├── data/
│   ├── raw/
│   │   └── tech_employees.csv
│   └── processed/
│       └── tech_employees_processed.csv
│
├── pipeline/
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│   └── main.py
│
├── analysis/
│   └── 01_inspecao_inicial.ipynb
│
├── sql/
│   └── consultas_turnover.sql
│
├── docs/
│   └── fluxo-do-projeto.md
│
├── .gitignore
├── requirements.txt
└── README.md
```

A estrutura será ampliada conforme a implementação de novas funcionalidades.

## 1. Engenharia de Dados

### Extract

- Leitura da base original em CSV.
- Configuração do separador e do cabeçalho.
- Utilização de caminhos dinâmicos com pathlib.
- Preservação dos dados originais.

### Transform

- Mapeamento de variáveis categóricas.
- Codificação binária.
- One-Hot Encoding.
- Ordinal Encoding.
- Validação da qualidade e integridade dos dados.

Durante a refatoração, as transformações específicas de Machine Learning serão separadas das transformações de Engenharia de Dados.

### Data Quality

Atualmente, o pipeline possui 11 regras de validação:

- Identificadores únicos.
- Ausência de valores nulos.
- Ausência de registros duplicados.
- Integridade da variável-alvo.
- Faixa de idade entre 18 e 60 anos, conforme o escopo atual.
- Salários maiores que zero.
- Quantidade de empresas trabalhadas não negativa.
- Tempo de empresa não negativo.
- Anos no mesmo cargo não negativos.
- Anos desde a última promoção não negativos.
- Anos com o mesmo chefe não negativos.

### Load

- Exportação dos dados processados para CSV.
- Conexão com MySQL utilizando SQLAlchemy e PyMySQL.
- Gerenciamento de credenciais por variáveis de ambiente.
- Carregamento dos dados na tabela `funcionarios`.
- Validação manual dos registros carregados por consultas SQL.

Atualmente, é utilizada uma estratégia de carga completa, com substituição da tabela a cada execução.

## 2. Análise de Dados

Esta etapa terá como objetivo reproduzir e ampliar as análises anteriormente realizadas no Excel, utilizando Python, Pandas e SQL.

Análises planejadas:

- Estatísticas descritivas.
- Proporção de desligamentos.
- Análise por faixa etária.
- Relação entre salário e desligamento.
- Relação entre horas extras e desligamento.
- Análise de satisfação dos funcionários.
- Visualização de dados.
- Identificação de padrões associados ao turnover.

## 3. Machine Learning

Será desenvolvido um modelo de classificação para investigar padrões associados ao desligamento de funcionários.

Etapas planejadas:

- Pré-processamento dos dados.
- Feature Engineering.
- Separação dos conjuntos de treinamento e teste.
- Treinamento de modelos de classificação.
- Avaliação de desempenho.
- Análise do desbalanceamento das classes.
- Comparação entre modelos.

## 4. Dashboard

Será desenvolvido um dashboard para apresentar os principais indicadores, resultados das análises e métricas do projeto.

As ferramentas consideradas são Power BI e Streamlit.

## Resultados Atuais

| Indicador | Resultado |
|---|---:|
| Registros originais | 1.470 |
| Registros processados | 1.470 |
| Colunas originais | 21 |
| Colunas após transformação | 29 |
| Valores nulos após transformação | 0 |
| Registros duplicados | 0 |
| Funcionários que permaneceram | 1.233 |
| Funcionários que saíram | 237 |
| Proporção de desligamentos na base | 16,12% |
| Validações aprovadas | 11 |

## Como Executar

### Pré-requisitos

- Python
- Git
- MySQL

### Clonar o repositório

```bash
git clone https://github.com/elias-ml-dev/pipeline-turnover.git
cd pipeline-turnover
```

### Instalar as dependências

```bash
python -m pip install -r requirements.txt
python -m pip install python-dotenv
```

A instalação adicional de `python-dotenv` é necessária enquanto a dependência não estiver registrada no arquivo requirements.txt.

### Configurar o banco de dados

No MySQL, execute:

```sql
CREATE DATABASE IF NOT EXISTS db_turnover;
```

Crie um arquivo `.env` na raiz do projeto:

```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=db_turnover
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
```

O arquivo `.env` não deve ser publicado no GitHub.

### Executar o pipeline

```bash
python -m pipeline.main
```

Após uma execução bem-sucedida, os dados serão disponibilizados no CSV processado e na tabela `funcionarios` do MySQL.

## Limitações Atuais

- O tratamento de exceções da carga precisa ser aprimorado.
- As validações precisam ser organizadas antes e depois das transformações.
- A estratégia atual de carga substitui a tabela existente.
- Ainda não existem testes automatizados.
- A arquitetura Medalhão ainda não foi implementada.

## Roadmap

- [x] Análise exploratória inicial
- [x] Desenvolvimento do ETL
- [x] Implementação das validações iniciais
- [x] Integração com MySQL
- [x] Execução integrada do pipeline
- [ ] Aprimoramento do tratamento de exceções
- [ ] Refatoração e organização das validações
- [ ] Centralização das configurações
- [ ] Implementação de logging
- [ ] Implementação da arquitetura Medalhão
- [ ] Testes automatizados com Pytest
- [ ] Containerização com Docker
- [ ] Integração com Docker Compose
- [ ] Orquestração com Apache Airflow
- [ ] Análise de Dados com Python e SQL
- [ ] Desenvolvimento do modelo de Machine Learning
- [ ] Desenvolvimento do dashboard
- [ ] Avaliação de uma futura arquitetura em cloud

## Documentação

- [Fluxo do projeto](docs/fluxo-do-projeto.md)

Outros documentos, como diagramas de arquitetura e dicionário de dados, serão acrescentados conforme a evolução do projeto.

## Autor

Elias Santos Silva

Estudante de Inteligência Artificial e Machine Learning e Desenvolvimento de Sistemas, com interesse em Engenharia de Dados.

---

Projeto desenvolvido para fins de aprendizado e construção de portfólio na área de dados.