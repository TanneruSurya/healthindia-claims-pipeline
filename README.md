# HealthIndia TPA – Claims Data Pipeline

**Client:** HealthIndia Insurance TPA
**Platform:** Databricks (Unity Catalog, Delta Lake, PySpark, Workflows)
**Owner:** Data Engineering Team

---

## 1. Business context

HealthIndia is a Third Party Administrator (TPA). We process health insurance claims on behalf of insurers (STAR, ICICI).
Today the claims, operations and finance teams pull data manually from different files. They need **one reporting layer** for:

- **Claims tracking:** the latest status of every claim
- **TAT (Turn Around Time):** how many days from intimation to settlement
- **Settlement reporting:** claimed vs approved vs settled amounts, by insurer, hospital and diagnosis

## 2. Source systems

| # | Source | Sent by | Format | Frequency | Landing path |
|---|--------|---------|--------|-----------|--------------|
| 1 | Policyholder / member feed | Insurers (STAR = CSV, ICICI = pipe `\|` delimited) | CSV / TXT | Daily | `data/insurer_feeds/<yyyy-mm-dd>/` |
| 2 | Network hospital master | Provider network team | CSV | Weekly | `data/hospital_sftp/network_hospitals/` |
| 3 | Hospital admissions | Network hospitals (SFTP) | CSV | Daily | `data/hospital_sftp/admissions/<yyyy-mm-dd>/` |
| 4 | Claims | TPA claims system export | JSON (one record per line) + `.ctl` control file | Daily | `data/claims/<yyyy-mm-dd>/` |
| 5 | Reference data | Internal | CSV | Ad hoc | `data/reference/` |

> In production these files land in cloud storage (ADLS) through SFTP and ADF. For this project, the `data/` folder in this repo stands in for the SFTP landing zone.

Column details: see [docs/data_dictionary.md](docs/data_dictionary.md).

## 3. Requirements

### R1 – Ingestion (Bronze)
- Load every source file into Bronze Delta tables **as is**, with audit columns (`_source_file`, `_ingest_ts`, `_load_date`).
- Insurers sometimes add columns without telling us. The pipeline must **not fail** when that happens.

### R2 – Cleansing and validation (Silver)
- Standardise dates, gender, phone numbers, names and amounts.
- Apply data quality rules. Records that fail go to a **quarantine table** with the reason; good records go to Silver.
  - Mandatory keys must not be null (claim_id, policy_id, member_id, etc.)
  - Remove duplicates
  - Diagnosis code must exist in the ICD-10 reference
  - Claim status must be a valid status code
  - Policy / hospital referenced by a claim must exist
  - Dates and amounts must make sense
- Claims come again on later days with an updated status. Silver must keep the **latest status per claim**.

### R3 – Security
- Mask `member_name`, `phone` and `policy_id` for general users. Only the `claims_admin` group sees raw values.
- Control table access with Unity Catalog.

### R4 – Reporting (Gold)
- Claim status summary
- TAT report (intimation → settlement days)
- Settlement report by insurer / hospital / diagnosis category

### R5 – Operations
- Schedule as a daily job. Send an email alert on failure.
- **Reprocessing:** it must be possible to reload any single date (for example a late or corrected file) **without creating duplicates**.
- **Reconciliation:** compare source `.ctl` counts and amounts against what was loaded.

## 4. Known operational issue
The claims file for **2024-07-16** was not delivered on time. It is in `data/_late_delivery/` and will be "delivered" later in the project to test the reprocessing flow. Do not load it on day 1.

## 5. Ways of working
- Never commit directly to `main`. Create a branch per task: `feature/<task-name>`.
- Raise a Pull Request for every change.
- Notebooks go in `notebooks/`, organised by layer (`00_setup`, `01_bronze`, `02_silver`, `03_gold`).
- No real or production data in Git. All data here is synthetic.
