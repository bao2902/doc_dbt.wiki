# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/013df142-b278-4d8d-9d77-5753df1152fc" />

# Concepts

## dbt Cloud

dbt Cloud is the managed, cloud-hosted platform for dbt (data build tool)—the industry standard framework for the "Transformation" layer in modern data architecture (ELT).
* While the open-source dbt Core is a command-line interface (CLI) tool that you run locally or orchestrate manually (e.g., via Airflow or GitHub Actions), dbt Cloud provides a centralized, web-based environment to develop, test, schedule, document, and monitor dbt projects at scale without managing infrastructure.

## Service Token

Service Token is a dedicated API key designed for machine-to-machine (M2M) authentication. It allows external services—such as CI/CD pipelines (GitHub Actions), orchestrators (Apache Airflow, Dagster), or custom scripts—to interact with the dbt Cloud Administrative API without tying the integration to a personal user account.

## Deployment Profile

Deployment Profile (managed within Deployment Environments) is the configuration set that defines where and how your compiled dbt project executes when running scheduled jobs, CI/CD checks, or production workloads.
* Development Profile connects your personal workspace in the dbt Cloud IDE to a scratch/dev schema (e.g., dbt_jsmith), a Deployment Profile configures production-level access, credentials, target schemas, and execution settings.

## Deployment Environment

Deployment Environment is a structured, isolated configuration inside dbt Cloud that defines where, how, and with what credentials your dbt project executes when running non-development workloads (such as production schedules or CI/CD checks).
* While your Development Environment connects individual developers to their own personal scratch schemas (e.g., dbt_jsmith) inside the dbt Cloud IDE, a Deployment Environment acts as the dedicated execution environment for automated, production-grade jobs.

## Project

Project is the top-level container that ties together your Git repository (the SQL code), your warehouse connection (Snowflake), and your execution environments (Development and Production).
* It serves as the boundary for managing models, team permissions, API integrations, and orchestration jobs.

## Job

Job is a configured, repeatable set of dbt commands (such as dbt run, dbt test, or dbt build) executed within a specific Deployment Environment.
* Where dbt Studio is used for interactive ad-hoc development, a Job represents your automated production or continuous integration (CI) pipeline.

# Create dbt project in GitHub

https://github.com/bao2902/dbt_project_1

## File Structure

```text
dbt_project_1/
├── models/
│   ├── marts/
│   │   ├── hesidw_fact_category_edition_joined.sql   # Mart model joining category, edition, program, and delivery data
│   │   └── hesidw_fact_category_edition_joined.yml   # Documentation and data tests for the mart model
│   └── staging/
│       ├── __sources.yml                             # Source definitions pointing to Snowflake tables
│       ├── hesidw_dim_delivery.sql                   # Staging model for delivery dimension records
│       ├── hesidw_dim_program.sql                    # Staging model for program dimension records
│       ├── hesidw_fact_test_taking_category.sql      # Staging model for category-level test-taking facts
│       └── hesidw_fact_test_taking_edition.sql       # Staging model for edition-level test-taking facts
├── dbt_project.yml                                   # Core dbt project configuration and materialization defaults
├── package-lock.yml                                  # Lockfile recording exact installed package versions
└── packages.yml                                      # Lists external dbt packages to install via dbt deps
```

# Use dbt Cloud to transform data in Snowflake

## Create dbt Cloud GitHub Integration

Account Settings > Personal profile > Linked accounts > GitHub > Configure integration in GitHub

* You have connected the dbt GitHub app to the following accounts: bao2902

## Create dbt Cloud Service Token

Bao's dbt Cloud Account (70471823518542) > Account Settings > API tokens > Service tokens > Create service token

* ServiceTokenTest2: dbtc_QV-g7OoESE•••••••••••••••

## Create dbt Cloud Snowflake Connection

Account Settings > Connections

* Type: Snowflake
* Connection name: SnowflakeConnection
* Account: GWEKWZX-CZ48845
* Database: ELS_SOURCE_SYSTEMS_DB_DEV
* Warehouse: COMPUTE_WH

**Credentials**

* Auth method: Key pair
* Username: dbt_service_user
* Private key: •••••••••••••••
* Private key passphrase: blank
* Role: TRANSFORMER_DEV
* Warehouse: COMPUTE_WH

## Create dbt Cloud Deployment Profile

Profile name: dbt_project_1_snowflake_profile

**Connection details**

* Connection: SnowflakeConnection
* Account: GWEKWZX-CZ48845
* Role: TRANSFORMER_DEV
* Database: ELS_SOURCE_SYSTEMS_DB_DEV
* Warehouse: COMPUTE_WH

**Deployment credentials**

* Auth method: Key pair
* Username: dbt_service_user
* Private key: •••••••••••••••
* Private key passphrase: •••••••••••••••
* Schema: SRC_NHE_INSIGHTS

**Connection overrides**

* Role: TRANSFORMER_DEV
* Database: ELS_SOURCE_SYSTEMS_DB_DEV
* Warehouse: COMPUTE_WH

## Create dbt Cloud Deployment Environment

Orchestration > Environments

* Environment name: dev_environment
* Environment type: deployment
* Set deployment type: General
* dbt version: v1 Latest
* Connection profiles: dbt_project_1_snowflake_profile

## Create dbt Cloud Project

Bao's dbt Cloud Account > Account Settings > Projects

* Project name: Project_1
* Repository: git://github.com/bao2902/dbt_project_1.git
* Development connection: SnowflakeConnection
* Profiles: dbt_project_1_snowflake_profile

## Create dbt Cloud Job

Orchestration > Jobs

**Job settings**

* Job name: dbt_project_1_cloud_job
* Environment: dev_environment

**Execution settings**

* Commands: dbt build

## Run dbt Cloud job

| Field / Step | Value / Details |
| :--- | :--- |
| **Status** | Success |
| **Run ID** | `#70471908633699` |
| **Environment** | `dev_environment` |
| **Job** | `dbt_project_1_cloud_job` |
| **dbt Version** | `v1 Latest` |
| **Timestamp** | Nov 28, 2026, 3:16 PM GMT+7 – Nov 28, 2026, 3:16 PM GMT+7 |
| **Duration** | 24s |
| **Commit / Reference** | `#7575843` |
| **Triggered By** | `ServiceTokenTest2` / `70471823454545` |
| **Time in Queue** | Prep time 2s |

### Run Steps

* **Clone git repository:** 0s (Success)
* **Create profile from connection `SnowflakeConnection`:** 0s (Success)
* **Invoke `dbt deps`:** 5s (Success)
* **Invoke `dbt build`:** 16s (Success)

# Use Fivetran to orchestrate dbt Cloud job

## Add dbt Cloud project to Fivetran

Fivetran > Transformations > Manage Projects > dbt Cloud

* Destination: snowflake_destination

**Grant Fivetran access to your dbt Cloud jobs**

* Service Provider: AWS
* Region: US region

**Change Access and Discovery API URL**

* Access URL: https://mq862.us1.dbt.com
* Discovery API URL: https://mq862.us1.dbt.com/graphql
* Service Token: •••••••••••••••••••••••••••••••••••••••••••••••••••••••
* Account: Bao's dbt Cloud Account (70471823518542)
* Project: Project_1 (70471823535432)

## Add Fivetran transformation to orchestrate dbt Cloud job

Fivetran > Transformations > Add transformation

* Select a destination: snowflake_destination
* Select project type: dbt Cloud

Orchestrate job > dbt_project_1_cloud_job (dbt job create above)

* Transformation name: dbt_project_1_cloud_job

## Run Fivetran transformation to trigger dbt Cloud job

### Execution Overview

| Detail | Value |
| :--- | :--- |
| **Job Name** | `dbt_project_1_cloud_job` |
| **Destination** | `snowflake_destination` (`SnowflakeConnection`) |
| **Git Commit** | `7575843ca9f97b8eb62e7cf7ebb7a63118f28060` (default branch) |
| **Package Installed** | `dbt-labs/dbt_utils` (`v1.4.1`) |
| **Discovered Resources** | 5 models, 5 data tests, 4 sources, 688 macros |
| **Concurrency / Target** | 4 threads (`target='default'`) |
| **Target Schema** | `SRC_NHE_INSIGHTS` |
| **dbt Build Duration** | `4.13s` (1 table model, 4 view models, 5 data tests) |
| **Final Result** | `PASS=10`, `WARN=0`, `ERROR=0`, `SKIP=0`, `NO-OP=0`, `REUSED=0`, `TOTAL=10` |

### Models Built

| # | Object | Type | Status & Duration |
| :--- | :--- | :--- | :--- |
| 1 | `SRC_NHE_INSIGHTS.hesidw_dim_delivery` | View | `SUCCESS 1` in `0.45s` |
| 2 | `SRC_NHE_INSIGHTS.hesidw_dim_program` | View | `SUCCESS 1` in `0.75s` |
| 3 | `SRC_NHE_INSIGHTS.hesidw_fact_test_taking_category` | View | `SUCCESS 1` in `0.76s` |
| 4 | `SRC_NHE_INSIGHTS.hesidw_fact_test_taking_edition` | View | `SUCCESS 1` in `0.77s` |
| 5 | `SRC_NHE_INSIGHTS.hesidw_fact_category_edition_joined` | Table | `SUCCESS 13000` in `1.32s` |

### Data Tests Executed

| # | Test Name | Status & Duration |
| :--- | :--- | :--- |
| 6 | `not_null_hesidw_fact_category_edition_joined_category_key` | `PASS` in `0.26s` |
| 7 | `not_null_hesidw_fact_category_edition_joined_delivery_key` | `PASS` in `0.28s` |
| 8 | `not_null_hesidw_fact_category_edition_joined_edition_key` | `PASS` in `0.27s` |
| 9 | `not_null_hesidw_fact_category_edition_joined_program_key` | `PASS` in `0.51s` |
| 10 | `not_null_hesidw_fact_category_edition_joined_test_taker_key` | `PASS` in `0.22s` |

### Raw Execution Output

```text
Cloning into '/restricted-chroot/tmp/jobs/70471908633699/target'...
Successfully cloned repository.
Checking out default branch
Checked out to 7575843ca9f97b8eb62e7cf7ebb7a63118f28060.
Create profile from connection SnowflakeConnection
08:16:34  Running dbt...
08:16:34  State adapter: dbt-state v2.64.4 is disabled
08:16:35  Installing dbt-labs/dbt_utils
08:16:35  Installed from version 1.4.1
08:16:35  Up to date!
08:16:40  Running dbt...
08:16:42  State adapter: dbt-state v2.64.4 is disabled
08:16:43  Found 5 models, 5 data tests, 4 sources, 688 macros
08:16:43  Concurrency: 4 threads (target='default')
08:16:44  1 of 10 START sql view model SRC_NHE_INSIGHTS.hesidw_dim_delivery .............. [RUN]
08:16:44  2 of 10 START sql view model SRC_NHE_INSIGHTS.hesidw_dim_program ............... [RUN]
08:16:44  3 of 10 START sql view model SRC_NHE_INSIGHTS.hesidw_fact_test_taking_category . [RUN]
08:16:44  4 of 10 START sql view model SRC_NHE_INSIGHTS.hesidw_fact_test_taking_edition .. [RUN]
08:16:45  1 of 10 OK created sql view model SRC_NHE_INSIGHTS.hesidw_dim_delivery ......... [SUCCESS 1 in 0.45s]
08:16:45  2 of 10 OK created sql view model SRC_NHE_INSIGHTS.hesidw_dim_program .......... [SUCCESS 1 in 0.75s]
08:16:45  3 of 10 OK created sql view model SRC_NHE_INSIGHTS.hesidw_fact_test_taking_category [SUCCESS 1 in 0.76s]
08:16:45  4 of 10 OK created sql view model SRC_NHE_INSIGHTS.hesidw_fact_test_taking_edition [SUCCESS 1 in 0.77s]
08:16:45  5 of 10 START sql table model SRC_NHE_INSIGHTS.hesidw_fact_category_edition_joined [RUN]
08:16:47  5 of 10 OK created sql table model SRC_NHE_INSIGHTS.hesidw_fact_category_edition_joined [SUCCESS 13000 in 1.32s]
08:16:47  6 of 10 START test not_null_hesidw_fact_category_edition_joined_category_key ... [RUN]
08:16:47  7 of 10 START test not_null_hesidw_fact_category_edition_joined_delivery_key ... [RUN]
08:16:47  8 of 10 START test not_null_hesidw_fact_category_edition_joined_edition_key .... [RUN]
08:16:47  9 of 10 START test not_null_hesidw_fact_category_edition_joined_program_key .... [RUN]
08:16:47  6 of 10 PASS not_null_hesidw_fact_category_edition_joined_category_key ......... [PASS in 0.26s]
08:16:47  10 of 10 START test not_null_hesidw_fact_category_edition_joined_test_taker_key [RUN]
08:16:47  8 of 10 PASS not_null_hesidw_fact_category_edition_joined_edition_key .......... [PASS in 0.27s]
08:16:47  7 of 10 PASS not_null_hesidw_fact_category_edition_joined_delivery_key ......... [PASS in 0.28s]
08:16:47  10 of 10 PASS not_null_hesidw_fact_category_edition_joined_test_taker_key ...... [PASS in 0.22s]
08:16:47  9 of 10 PASS not_null_hesidw_fact_category_edition_joined_program_key .......... [PASS in 0.51s]
08:16:47  Finished running 1 table model, 5 data tests, 4 view models in 0 hours 0 minutes and 4.13 seconds (4.13s).
08:16:47  Completed successfully
08:16:47  Done. PASS=10 WARN=0 ERROR=0 SKIP=0 NO-OP=0 REUSED=0 TOTAL=10
```



