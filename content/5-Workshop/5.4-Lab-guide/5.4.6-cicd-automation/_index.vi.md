---
title: "Tự động hóa CI/CD bằng GitHub Actions"
date: 2026-12-11
weight: 6
chapter: false
pre: "<b>5.4.6.</b>"
---

Để đảm bảo các tầng Lakehouse Silver và Gold được làm mới tự động mỗi ngày sau khi tiếp nhận dữ liệu hoàn tất, bạn sẽ cấu hình và xác minh workflow CI/CD GitHub Actions.

### 1. Kiểm tra cấu hình workflow hằng ngày

Mở .github/workflows/dbt_daily.yml ở thư mục gốc repository và xác minh lịch chạy, cách truyền AWS credential, tạo dbt profile động và lệnh build:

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

### 2. Cấu hình Repository Secrets trên GitHub

1. Mở repository trên GitHub và đi đến **Settings** → **Secrets and variables** → **Actions**.
2. Chọn **New repository secret** và tạo hai repository secret tương ứng với AWS IAM credential:
   - **AWS_ACCESS_KEY_ID**
   - **AWS_SECRET_ACCESS_KEY**

**[Vị trí ảnh 5.4.6-A: Repository Secrets trong GitHub Actions]**

![Repository Secrets trong GitHub Actions](/images/5-Workshop/5.4-Lab-guide/5.4.6-cicd-automation/github-repo-secrets.png)

### 3. Chạy kiểm tra xác thực trực tiếp

1. Đi đến thẻ **Actions** trong repository GitHub.
2. Chọn **Daily dbt Build (Silver & Gold)** ở thanh bên trái.
3. Chọn **Run workflow** → **Run workflow** trên nhánh chính.
4. Mở lần chạy workflow đang hoạt động và xác nhận bước **Run dbt build (Models + Tests)** hoàn tất với dấu kiểm xanh cho cả 13 model và 127 bài kiểm tra chất lượng dữ liệu tự động.

**[Vị trí ảnh 5.4.6-B: Workflow Daily dbt Build trong GitHub Actions]**

![Workflow Daily dbt Build trong GitHub Actions](/images/5-Workshop/5.4-Lab-guide/5.4.6-cicd-automation/github-actions.png)