# Architecture

![image](https://github.com/user-attachments/assets/3dbdb67a-4306-4a3b-bf40-8f4ffbe051be)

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

# Use dbt Cloud to transform data in Snowflake

![image](https://github.com/user-attachments/assets/eb135969-47c1-4294-bad5-bee492ad53f2)

## Create GitHub Integration

Account Settings > Personal profile > Linked accounts > GitHub > Configure integration in GitHub

* You have connected the dbt GitHub app to the following accounts: bao2902

## Create Service Token

Bao's dbt Cloud Account (70471823518542) > Account Settings > API tokens > Service tokens > Create service token

* ServiceTokenTest2: dbtc_QV-g7OoESE•••••••••••••••

## Create Snowflake Connection

Account Settings > Connections

* Type: Snowflake
* Connection name: SnowflakeConnection
* Account: GWEKWZX-CZ48845
* Database: FIVETRAN_TRIALS_PROD_DB
* Warehouse: COMPUTE_WH

**Credentials**

* Auth method: Key pair
* Username: dbt_service_user
* Private key: •••••••••••••••
* Private key passphrase: blank
* Role: TRANSFORMER_DEV
* Warehouse: COMPUTE_WH

## Create Deployment Profile

Profile name: profile_1

**Connection details**

* Connection: SnowflakeConnection
* Account: GWEKWZX-CZ48845
* Role: TRANSFORMER_DEV
* Database: FIVETRAN_TRIALS_PROD_DB
* Warehouse: COMPUTE_WH

**Deployment credentials**

* Auth method: Key pair
* Username: dbt_service_user
* Private key: •••••••••••••••
* Private key passphrase: •••••••••••••••
* Schema: dbt_nguyenvietb

**Connection overrides**

* Role: TRANSFORMER_DEV
* Database: FIVETRAN_TRIALS_PROD_DB
* Warehouse: COMPUTE_WH

## Create Deployment Environment

Orchestration > Environments

* Environment name: environment_1
* Environment type: deployment
* Set deployment type: General
* dbt version: v1 Latest
* Connection profiles: profile_1

## Create Project

Bao's dbt Cloud Account > Account Settings > Projects

* Project name: Project_1
* Repository: git://github.com/bao2902/dbt_project.git
* Development connection: SnowflakeConnection
* Profiles: profile_1

## Create Job

Orchestration > Jobs

**Job settings**

* Job name: job_1
* Environment: environment_1

**Execution settings**

* Commands: dbt build

## Create dbt model

**models\marts\dimDelivery_DBT_FiveTran.sql**

> {{ config(materialized='table') }}

>   with source_data as (
>       select 
>         "DeliveryKey" as delivery_key,
>         "Description" as description,
>         "SessionID" as session_id,
>         "PkgExecutionkey" as pkg_execution_key,
>         upper("Description") as new_description
>       from FIVETRAN_TRIALS_PROD_DB."dbo"."dimDelivery"
>   )

>   select *
>   from source_data

## Run dbt job and check Snowflake

Check Snowflake to see the “DIMDELIVERY_DBT_FIVETRAN” table created. The table is the same name as the “dimDelivery_DBT_FiveTran.sql” dbt model above.

![image](https://github.com/user-attachments/assets/7a5add45-00be-43c7-9327-3eca338a4269)

# Use Fivetran Cloud to orchestrate dbt job

![image](https://github.com/user-attachments/assets/9c5d1145-41a0-475b-a647-a83709904259)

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

## Add transformation to orchestrate dbt job

Fivetran > Transformations > Add transformation

* Select a destination: snowflake_destination
* Select project type: dbt Cloud

Orchestrate job > job_1 (dbt job create above)

* Transformation name: job_1

## Create another dbt model

**models\marts\dimDelivery_DBT_FiveTran_1.sql**

> {{ config(materialized='table') }}

>   with source_data as (
>       select 
>         "DeliveryKey" as delivery_key,
>         "Description" as description,
>         "SessionID" as session_id,
>         "PkgExecutionkey" as pkg_execution_key,
>         upper("Description") as new_description
>       from FIVETRAN_TRIALS_PROD_DB."dbo"."dimDelivery"
>   )

>   select *
>   from source_data

## Run Fivetran transformation and check Snowflake

Fivetran > Transformations > job_1

## Check Snowflake

Check Snowflake to see the “DIMDELIVERY_DBT_FIVETRAN_1” table created. The table is the same name as the “dimDelivery_DBT_FiveTran_1.sql” dbt model above.

<img alt="image" src="https://github.com/user-attachments/assets/e932ff3e-d12a-4825-93d3-4767ac0dd49c" />


