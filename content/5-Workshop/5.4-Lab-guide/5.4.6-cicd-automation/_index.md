---
title: "Automate CI/CD with GitHub Actions"
date: 2026-12-11
weight: 6
chapter: false
pre: "<b>5.4.6.</b>"
---

To ensure the Silver and Gold Lakehouse layers refresh automatically every day after ingestion completes, you will configure and verify the GitHub Actions CI/CD workflow.

### 1. Inspect the Daily Workflow Configuration

Open .github/workflows/dbt_daily.yml in the repository root and verify the schedule, AWS credential injection, dynamic dbt profile creation, and build command:

```yaml
name: Daily dbt Build (Silver & Gold)

on:
  schedule:
    # Runs at 17:15 UTC (00:15 AM UTC+7), 15 mins after AWS Step Functions finishes
    - cron: "15 17 * * *"
  workflow_dispatch: # Allows manual trigger from GitHub UI anytime

jobs:
  dbt_build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./laplaptech

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dbt-athena
        run: |
          pip install --upgrade pip
          pip install dbt-core dbt-athena-community

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Create dbt profiles.yml
        run: |
          mkdir -p ~/.dbt
          cat <<EOF> ~/.dbt/profiles.yml
          laplaptech:
            target: dev
            outputs:
              dev:
                type: athena
                s3_staging_dir: s3://laplaptech-gold/athena-query-results/
                s3_data_dir: s3://laplaptech-silver/
                s3_data_naming: schema_table_unique
                region_name: us-east-1
                schema: laplaptech_silver
                database: awsdatacatalog
                work_group: laplaptech-workgroup
                threads: 4
          EOF

      - name: Run dbt build (Models + Tests)
        run: dbt build
```

### 2. Configure GitHub Repository Secrets

1. Open your repository on GitHub and navigate to **Settings** → **Secrets and variables** → **Actions**.
2. Click **New repository secret** and create two repository secrets matching your AWS IAM credentials:
   - **AWS_ACCESS_KEY_ID**
   - **AWS_SECRET_ACCESS_KEY**

**[Image Placeholder 5.4.6-A: GitHub Actions Repository Secrets]**

*Insert a screenshot of your GitHub repository Secrets and variables → Actions page showing AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY configured.*

### 3. Trigger a Live Verification Run

1. Navigate to the **Actions** tab in your GitHub repository.
2. Select **Daily dbt Build (Silver & Gold)** in the left sidebar.
3. Click **Run workflow** → **Run workflow** on the main branch.
4. Click into the active workflow run and confirm that the **Run dbt build (Models + Tests)** step completes with green checkmarks across all 13 models and 127 automated data quality tests.

**[Image Placeholder 5.4.6-B: GitHub Actions Daily dbt Build Workflow]**

*Insert a screenshot of the GitHub Actions UI showing a successful green run of Daily dbt Build (Silver & Gold).*