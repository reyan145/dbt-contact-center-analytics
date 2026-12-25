# dbt Contact Center Analytics

An end-to-end dbt + BigQuery analytics engineering project that transforms raw contact center data (calls, agents, and post-call surveys) into tested, documented dimension and fact tables powering a live BI dashboard.

---

## Live Dashboard

**[View Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiY2EyY2RhYjUtNjRhNC00MDRmLWE1NzEtMzc4NDVmNGFmMDc0IiwidCI6IjJmODc0OTkzLTM0ZGMtNGVkZi1iNmRhLTZkMzllMjAyYzFlNyIsImMiOjEwfQ%3D%3D)**

[![Contact Center Analytics Dashboard](docs/dashboard.png)](https://app.powerbi.com/view?r=eyJrIjoiY2EyY2RhYjUtNjRhNC00MDRmLWE1NzEtMzc4NDVmNGFmMDc0IiwidCI6IjJmODc0OTkzLTM0ZGMtNGVkZi1iNmRhLTZkMzllMjAyYzFlNyIsImMiOjEwfQ%3D%3D)

---

## Architecture & Lineage

The project follows a layered dbt modeling approach (**staging → intermediate → marts**) on Google BigQuery.

```mermaid
flowchart LR
    subgraph Sources["Sources (contact_center)"]
        S1["agents"]
        S2["calls"]
        S3["surveys"]
    end

    subgraph Staging["Staging (Views)"]
        STG1["stg_agents"]
        STG2["stg_calls"]
        STG3["stg_surveys"]
    end

    subgraph Intermediate["Intermediate (Views)"]
        INT1["int_surveys_cleaned"]
        INT2["int_daily_call_metrics"]
    end

    subgraph Marts["Marts (Tables)"]
        DIM1["dim_agents"]
        FCT1["fct_call_metrics"]
        FCT2["fct_daily_call_metrics"]
        FCT3["fct_agent_metrics"]
    end

    EXP["contact_center_dashboard<br/>(Exposure)"]

    S1 --> STG1
    S2 --> STG2
    S3 --> STG3

    STG1 --> DIM1
    STG2 --> INT1
    STG3 --> INT1

    STG2 --> FCT1
    INT1 --> FCT1

    STG2 --> INT2
    INT1 --> INT2

    INT2 --> FCT2
    FCT1 --> FCT3

    FCT2 --> EXP
    DIM1 --> EXP
```

---

## Models & Key Metrics

### Model Layers

| Layer | Model | Materialization | Description |
| :--- | :--- | :--- | :--- |
| Staging | `stg_agents` | View | Selects agent attributes (`agent_id`, `name`, `team`, `shift`, `hire_date`) from source `agents`. |
| Staging | `stg_calls` | View | Casts `call_start`/`call_end` to `TIMESTAMP` and derives `call_date` and `call_hour`. |
| Staging | `stg_surveys` | View | Selects survey records (`survey_id`, `call_id`, `customer_id`, `csat_score`, `nps_score`, `sentiment`). |
| Intermediate | `int_surveys_cleaned` | View | Joins surveys with call context and normalizes anomalous `csat_score = 5` ratings on `Unresolved` calls to `1`. |
| Intermediate | `int_daily_call_metrics` | View | Aggregates daily call volume, handle/wait times, resolution/SLA counts, inbound/outbound split, and average CSAT. |
| Marts | `dim_agents` | Table | Agent dimension (`agent_id`, `name`, `team`, `shift`). |
| Marts | `fct_call_metrics` | Table | Call-grain fact table enriched with cleaned `csat_score`, `nps_score`, and `sentiment`. |
| Marts | `fct_daily_call_metrics` | Table | Daily KPI rollup using the reusable `calculate_rate` macro for FCR and service level. |
| Marts | `fct_agent_metrics` | Table | Agent-day KPI rollup (`total_calls`, AHT, wait time, FCR, service level, average CSAT). |

### Key Metrics

| Metric | Definition |
| :--- | :--- |
| **Call Volume** | Total calls, segmented into `inbound_calls` and `outbound_calls` |
| **Average Handle Time (AHT)** | Average `duration_seconds` per call |
| **Average Wait Time** | Average `wait_time_seconds` (`0` for outbound calls) |
| **First-Call Resolution (FCR)** | `resolved_calls / total_calls × 100` (rounded to 2 decimals) |
| **Service Level (SLA)** | Percentage of calls with `wait_time_seconds <= 30` (`service_level` / `service_level_pct`) |
| **CSAT & NPS** | Cleaned customer satisfaction (1–5) and Net Promoter Score (0–10), plus sentiment |

### Data Quality Tests

- **Schema tests** ([models/schema.yml](models/schema.yml)):
  - `dim_agents.agent_id`: `unique`, `not_null`
  - `fct_daily_call_metrics.call_date`: `not_null`
- **Singular business-rule test** ([tests/test_csat_logic.sql](tests/test_csat_logic.sql)):
  - Fails if any `Unresolved` call still carries `csat_score = 5` in `int_surveys_cleaned`.

---

## Project Structure

```text
.
├── .github/workflows/dbt_ci.yml            # GitHub Actions CI workflow (PR checks)
├── docs/dashboard.png                      # Dashboard preview screenshot
├── macros/metrics.sql                      # Reusable calculate_rate() macro
├── models/
│   ├── staging/contact_center/
│   │   ├── _src_contact_center.yml         # BigQuery source definitions
│   │   ├── stg_agents.sql
│   │   ├── stg_calls.sql
│   │   └── stg_surveys.sql
│   ├── intermediate/
│   │   ├── int_daily_call_metrics.sql
│   │   └── int_surveys_cleaned.sql
│   ├── marts/
│   │   ├── dim_agents.sql
│   │   ├── fct_agent_metrics.sql
│   │   ├── fct_call_metrics.sql
│   │   └── fct_daily_call_metrics.sql
│   ├── exposures.yml                       # Dashboard exposure metadata
│   └── schema.yml                          # Model documentation & schema tests
├── tests/
│   └── test_csat_logic.sql                 # Singular data quality test
├── dbt_project.yml                         # Project configuration
└── generate_contact_center_data.py         # Synthetic dataset generator (pandas)
```

---

## Local Setup & Usage

### Prerequisites
- Python **3.11+** (3.11 or 3.12 recommended)
- A Google Cloud project with BigQuery enabled
- Either Application Default Credentials (`gcloud auth application-default login`) or a BigQuery service account keyfile

### 1. Clone the repository & create a virtual environment
```bash
git clone https://github.com/reyan145/dbt-contact-center-analytics.git
cd dbt-contact-center-analytics

python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install dbt-core dbt-bigquery pandas
```

### 2. Configure your dbt profile
Create or update `~/.dbt/profiles.yml`:

**Option A — OAuth (local development with `gcloud`):**
```yaml
dbt_contact_center:
  target: dev
  outputs:
    dev:
      type: bigquery
      method: oauth
      project: your-gcp-project-id
      dataset: contact_center_data
      location: US
      priority: interactive
      threads: 4
```

**Option B — Service account keyfile (recommended for CI / automation):**
```yaml
dbt_contact_center:
  target: dev
  outputs:
    dev:
      type: bigquery
      method: service-account
      project: your-gcp-project-id
      dataset: contact_center_data
      location: US
      threads: 4
      keyfile: /path/to/your-key.json
```

> **Note:** Make sure the `database` in `models/staging/contact_center/_src_contact_center.yml` matches your BigQuery project ID (or set it to `"{{ target.database }}"` so it follows whichever project is configured in `profiles.yml`).

### 3. (Optional) Generate & load synthetic sample data
[generate_contact_center_data.py](generate_contact_center_data.py) generates 730 days (2 years) of realistic contact center CSVs into `seeds/` (gitignored):
- **50 agents** across `Sales`, `Support`, `Tech`, and `Billing`
- **Weekday/weekend, hourly peak, and seasonal call volume** (summer & December spikes, January dip)
- **Correlated post-call surveys** (~30% response rate) linking wait time and resolution status to CSAT, NPS, and sentiment

```bash
python generate_contact_center_data.py
dbt seed
```

### 4. Run & test the dbt project
```bash
dbt deps
dbt run
dbt test
```

> **Tip:** If you generated CSVs in `seeds/`, avoid running plain `dbt build` directly. Because `stg_*` models read via `source()` rather than `ref()`, dbt has no dependency edge between the seed nodes and staging models and will drop/reload seed tables concurrently with `stg_*` and tests. Run `dbt seed && dbt build --exclude resource_type:seed` instead.

### 5. Build & browse dbt documentation
```bash
dbt docs generate
dbt docs serve
```

---

## CI / CD

Every pull request targeting `main` runs [.github/workflows/dbt_ci.yml](.github/workflows/dbt_ci.yml):
1. Checks out the repository and sets up Python 3.11.
2. Installs `dbt-core` and `dbt-bigquery`.
3. Writes `~/.dbt/profiles.yml` targeting BigQuery project `dbt-saas-analytics` and dataset `contact_center_data`.
4. Authenticates using the `DBT_BIGQUERY_KEYFILE_JSON` repository secret.
5. Runs `dbt deps` and `dbt test`.

---

## Author

**Quazi Aritra Reyan**
- GitHub: [@reyan145](https://github.com/reyan145)
- LinkedIn: [quazi-reyan](https://linkedin.com/in/quazi-reyan)

---

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).
