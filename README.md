# lakehouse-sismico-aovivo
Pipeline medalhão de terremotos no Databricks, configurado com **Databricks Asset Bundles (DAB)**.

## Estrutura do Bundle

- `databricks.yml` — Configuração principal do bundle, variáveis (`ano`, `extrair`) e targets (`dev`, `prod`).
- `resources/lakehouse_sismico_job.yml` — Definição do job `lakehouse_sismico_pipeline` com as tasks:
  - `bronze_usgs` e `bronze_emsc` (`bronze_ingestao.py`)
  - `silver_usgs` e `silver_emsc` (`03_silver.py`)
  - `gold_terremotos` (`04_gold.py`)

## Como usar

1. Autentique-se no workspace Databricks:
   ```bash
   databricks auth login --host <URL_DO_WORKSPACE>
   ```
2. Valide o bundle:
   ```bash
   databricks bundle validate
   ```
3. Faça o deploy para o ambiente `dev` (padrão) ou `prod`:
   ```bash
   databricks bundle deploy -t dev
   ```
4. Execute o pipeline:
   ```bash
   databricks bundle run lakehouse_sismico_pipeline -t dev
   ```
   Para sobrescrever variáveis na execução/deploy:
   ```bash
   databricks bundle deploy -t dev --var="ano=2024" --var="extrair=sim"
   ```
