# Data Dictionary

## 1. Member feed – `insurer_feeds/<date>/<INSURER>_members_<yyyymmdd>.csv|txt`
One row per insured member. A family-floater policy has many members.

| Column | Description | Expected format |
|---|---|---|
| policy_id | Policy number | `STR-123456` / `ICI-123456` |
| member_id | Member number under the policy | `<policy_id>-01` |
| member_name | Insured person name | Text (**PII**) |
| relationship | Relation to primary insured | SELF / SPOUSE / SON / DAUGHTER |
| dob | Date of birth | Insurer specific |
| gender | Gender | M / F |
| phone | Mobile number | 10 digits (**PII**) |
| email | Email | |
| city, state | Address | |
| sum_insured | Cover amount (INR) | Number |
| policy_start_date, policy_end_date | Policy period | STAR: dd-MM-yyyy, ICICI: yyyy-MM-dd |
| endorsement_type | NEW = new member, MODIFY = change to an existing member | |

ICICI files are **pipe (`|`) delimited** with a `.txt` extension.

## 2. Hospital master – `hospital_sftp/network_hospitals/hospitals_master_<yyyymmdd>.csv`
| Column | Description |
|---|---|
| hospital_id | Unique hospital code `HSP001` |
| hospital_name, city, state | |
| tier | Tier1 / Tier2 / Tier3 city |
| is_network | Y = network (cashless) hospital |
| empanelled_date | yyyy-MM-dd |
| tariff_category | A / B / C |

## 3. Admissions – `hospital_sftp/admissions/<date>/HSP_admissions_<yyyymmdd>.csv`
| Column | Description |
|---|---|
| admission_id | Unique admission number |
| hospital_id | FK → hospital master |
| member_id | FK → member |
| patient_name | **PII** |
| admission_date, discharge_date | dd/MM/yyyy |
| diagnosis_code | ICD-10 code |
| treatment_type | MEDICAL / SURGICAL |
| room_type | GENERAL / SEMI_PRIVATE / PRIVATE / ICU |
| estimated_cost | INR |

## 4. Claims – `claims/<date>/claims_<yyyymmdd>.json` (JSON Lines)
The same `claim_id` can appear in many daily files as its status changes. **`last_updated_ts` decides the latest version.**

| Field | Description |
|---|---|
| claim_id | Unique claim number |
| admission_id, policy_id, member_id, hospital_id | Keys |
| claim_type | CASHLESS / REIMBURSEMENT |
| intimation_date | Date the claim was registered (yyyy-MM-dd) |
| admission_date, discharge_date | yyyy-MM-dd |
| diagnosis_code | ICD-10 |
| claim_status | See `reference/claim_status_codes.csv` |
| billing.claimed_amount | Amount raised by hospital/member |
| billing.approved_amount | Amount approved after deductions |
| billing.settled_amount | Amount paid |
| billing.deductions[] | Array of `{type, amount}` |
| settlement_date | Date paid |
| rejection_reason | Filled when REJECTED |
| last_updated_ts | Timestamp of this status update |

### Control file – `claims_<yyyymmdd>.ctl`
Sent with every claims file. Use it for reconciliation.
```
file_name=claims_20240715.json
record_count=101
total_claimed_amount=13675500.00
```

## 5. Reference
- `reference/icd10_codes.csv`: valid diagnosis codes with category
- `reference/claim_status_codes.csv`: valid claim statuses; `is_final = Y` means the claim is closed
