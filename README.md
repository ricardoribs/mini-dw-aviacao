# Aviation Mini Data Warehouse

An end-to-end data engineering portfolio project for generating, loading, and analyzing synthetic airline operations data with Python and PostgreSQL.

## Executive Summary

The project generates 2,000 synthetic flight records, writes them to timestamped CSV files, loads company and flight-operation data into PostgreSQL, and explores the results in a Jupyter notebook.

The dataset simulates weather-related delays and cancellations. The climate relationship is encoded by the generator and is not a finding from real operational data. This repository is an educational demonstration, not an airline data product.

## Architecture

```mermaid
flowchart LR
    A[Python synthetic data generator] --> B[Timestamped CSV in data/raw]
    B --> C[Python ETL loader]
    C --> D[(PostgreSQL data warehouse)]
    D --> E[dim_companhia]
    D --> F[fato_operacoes]
    E --> G[Jupyter analysis notebook]
    F --> G
    D -. prerequisite view .-> H[view_clima_atraso]
    H --> G
```

The ETL currently loads one company dimension and one operations fact table. Although the generated CSV also includes aircraft, airport, and passenger fields, the current loader does not persist separate aircraft or airport dimensions, and it omits some source fields from the fact table.

## Data Generation

`src/generate_data.py` creates 2,000 synthetic records using three sample airlines and three Brazilian airports. It assigns weather conditions with these probabilities:

- Sunny: 70%
- Rain: 20%
- Storm: 10%

The generator assigns delays of 30 to 200 minutes only to storm scenarios. A storm scenario has a 20% cancellation probability. These rules intentionally create a relationship between weather and delays for demonstration purposes.

Each run writes a new file named `voos_<timestamp>.csv` under `data/raw` when the script is run from the `src` directory.

## Warehouse Tables and Analytics

The ETL creates or appends rows to `fato_operacoes` and loads airline codes into `dim_companhia`. The loader expects `dim_companhia` to already have an `id_companhia` column. No database DDL or schema bootstrap script is included in the repository.

The notebook, `analise_dados.ipynb`, contains two analyses:

- Average delay by weather condition, read from `view_clima_atraso`.
- Delay distribution by airline, queried by joining `fato_operacoes` and `dim_companhia`.

The repository does not define `view_clima_atraso`. Create the view after the first successful ETL run, or provide an equivalent view in the database before running the climate analysis.

## Technology Stack

- Python 3.12
- PostgreSQL 16
- pandas and NumPy for data handling
- Faker for synthetic aircraft registrations and dates
- SQLAlchemy and psycopg2 for database access
- Matplotlib and Seaborn for notebook visualizations
- Jupyter Notebook for analysis

## Repository Structure

```text
mini-dw-aviacao/
|-- data/raw/                 # Sample and generated flight CSV files
|-- img/                      # SQL and notebook result screenshots
|-- src/config.py             # Environment-based PostgreSQL connection
|-- src/generate_data.py      # Synthetic flight data generator
|-- src/dw_loader.py          # CSV-to-PostgreSQL ETL
|-- analise_dados.ipynb       # Exploratory SQL and visualization notebook
`-- README.md
```

## Run Locally

### Requirements

- Python 3.12
- PostgreSQL 16 or a compatible PostgreSQL instance
- A database named `dw_aviacao`
- Jupyter Notebook, if you want to run the analyses

Install the Python dependencies:

```bash
python -m pip install pandas numpy Faker SQLAlchemy psycopg2-binary python-dotenv matplotlib seaborn jupyter
```

### Configure the Database

Create a `.env` file in the repository root with the database connection values:

```dotenv
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dw_aviacao
DB_USER=postgres
DB_PASS=replace_with_your_password
```

Before running the ETL, create the company dimension expected by `src/dw_loader.py`:

```sql
CREATE TABLE IF NOT EXISTS dim_companhia (
    id_companhia SERIAL PRIMARY KEY,
    codigo_iata VARCHAR(10) UNIQUE NOT NULL,
    nome_companhia VARCHAR(100) NOT NULL,
    pais_origem VARCHAR(100)
);
```

The ETL creates `fato_operacoes` through pandas when it is absent. It appends fact rows on subsequent runs, so repeated loads can create duplicate operations.

### Generate and Load Data

The scripts use paths relative to the current working directory. Run them from `src` so their `../data/raw` and `../logs` paths resolve to folders inside the repository. Create the logs directory first:

```bash
python -c "from pathlib import Path; Path('logs').mkdir(exist_ok=True)"
cd src
python generate_data.py
python dw_loader.py
cd ..
```

The loader processes the most recently created CSV file in `data/raw`.

### Prepare the Climate View and Run the Notebook

After the ETL creates `fato_operacoes`, create the view expected by the climate analysis:

```sql
CREATE OR REPLACE VIEW view_clima_atraso AS
SELECT
    condicao_climatica,
    AVG(atraso_minutos) AS media_atraso
FROM fato_operacoes
GROUP BY condicao_climatica;
```

Open `analise_dados.ipynb` in Jupyter and run its cells. The notebook currently calls `load_dotenv('../.env')`; when its working directory is the repository root, update that path to `.env` or place the environment file one directory above the repository.

## Demonstration Results

### Airline Punctuality Ranking

![Airline punctuality ranking](img/Ranking%20SQL.png.PNG)

### Weather and Average Delay

![Weather impact on delays](img/Gr%C3%A1fico%20Clima.png.PNG)

### Delay Distribution by Airline

![Delay distribution by airline](img/Histograma.png.PNG)

## Scope and Limitations

- All flight data is synthetic. Airline and airport labels are sample values, not operational records.
- The weather-delay relationship is imposed by the generator and should not be interpreted as a statistical or causal result.
- The current ETL loads only `dim_companhia` and `fato_operacoes`; it does not build the aircraft and airport dimensions described in the previous documentation.
- Database schema creation and the `view_clima_atraso` definition are not automated by this repository.
- The loader appends fact rows and is not idempotent; rerunning it may duplicate records.
- The notebook's `.env` path and the scripts' relative file paths depend on the working directory.
- The repository does not include automated tests or a CI workflow.