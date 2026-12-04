# Phase A — Intake

Version: `phase-a-v1.0` (4 Dec 2026)

## Goal
Turn new job-alert emails into a clean list of unique vacancies, each with a JD ID, without losing any sighting.

## Reads
In addition to the common files (`RUN_EXECUTION.md` §2):
- Outlook, folder "Job Alert"
- `data/processed_emails.csv`, `data/alerts_raw.csv`, `data/intake.csv`
- Existing Excel `Job_Alert_Assessment_2026-11-05.xlsx`, sheet "Hard Disqualifier" (all earlier postings), read only

## Writes
`data/processed_emails.csv`, `data/alerts_raw.csv`, `data/intake.csv`, one line in `data/run_log.csv`

## Input
Every email in "Job Alert" whose message ID is **not** in `processed_emails.csv`, oldest first. Do not rely on the read/unread flag.

## Steps

### Step 1 — Extract
For each new email:
1. Copy every vacancy in it to `alerts_raw.csv`, one row per vacancy, as written in the email. Leave `dedup_result` empty.
2. Clean the link: keep the job's own URL and remove tracking parameters. Take `source_job_id` from the link if present (LinkedIn: the number in `/jobs/view/<id>`; Indeed: the `jk=` value). Otherwise leave it empty.
3. When the email is done, add it to `processed_emails.csv`.

### Steps 2 and 3 — De-duplicate and register (one pass, row by row)
Go through every row in `alerts_raw.csv` with an empty `dedup_result`, in order. For each row, do Step 2; if the result is `NEW`, do Step 3 before moving to the next row. That way a job appearing twice in the same run is caught.

### Step 2 — De-duplicate

**Normalise before comparing** (for comparison only, never change the stored text): lowercase; trim spaces and punctuation; remove gender endings like `(m/w/d)`, `(m/f/d)`, `(w/m/d)`, `(f/m/d)`; remove company legal forms like `GmbH`, `AG`, `SE`, `KG`, `Inc`, `Ltd`, `LLC`.

**Match rule:** two vacancies are the same job when their normalised **title + company** are the same. `location` and `source_job_id` are stored but not needed for the match: **location is ignored** by decision (watch list #8).

**Compare against:**
1. `intake.csv` (including rows registered earlier in this run)
2. The existing Excel

The order doesn't matter: a vacancy that matches the existing Excel is never registered, so one job can't match both.

**Result:**
| Matches | `dedup_result` | Action |
|---|---|---|
| A row in the existing Excel (any site) | `DUP_EXISTING of N###` | Not registered. Recorded only here in `alerts_raw.csv` (the Excel is read only) |
| A row in `intake.csv` from the **same** site | `DUP_EXISTING of N###` | Not registered. Add `[source] [email date]` to that row's `also_seen_on` |
| A row in `intake.csv` from a **different** site | `DUP_CROSS_PLATFORM of N###` | Not registered. Add `[source] [email date]` to that row's `also_seen_on` |
| Nothing | `NEW` | Go to Step 3 |

### Step 3 — Register (`NEW` rows only)
1. Assign the next JD ID (see `RUN_EXECUTION.md` §4).
2. Add the vacancy to `intake.csv`.
3. Set the raw row's `dedup_result` to `NEW → N###`.

## Done when
Every new email is in `processed_emails.csv`, and every row in `alerts_raw.csv` has a `dedup_result`.

## Columns

**`processed_emails.csv`:** `email_id`, `email_received_at`, `sender`, `subject`, `vacancies_found`, `processed_at`, `run_id`

**`alerts_raw.csv`:** `raw_id` (`email_id` + position in the email), `email_id`, `email_received_at`, `source` (LinkedIn / Indeed / XING / …), `company`, `title`, `location`, `link`, `source_job_id`, `dedup_result`, `run_id`

**`intake.csv`:**
| Column | Content |
|---|---|
| `jd_id` | e.g. N647 |
| `source` | Site of the first sighting |
| `email_received_at` | When the first alert reached the inbox |
| `source_email_id` | Message ID of the first alert |
| `company`, `title`, `location` | As written in the first alert |
| `link` | Cleaned job URL |
| `source_job_id` | From the link, if present |
| `registered_at` | When Phase A registered it |
| `also_seen_on` | Later sightings: `[source] [email date]; …` |
| `run_id` | Phase A run that registered it |

## Run log line
`processed` = emails processed. `counts` = vacancies seen; `NEW`; `DUP_EXISTING`; `DUP_CROSS_PLATFORM`.
