# Phase B — Fetch

Version: `phase-b-v1.0` (4 Dec 2026)

## Goal
Store the complete job description of every registered vacancy, word for word, so Phase C can assess it without opening the web page again.

## Reads
In addition to the common files (`RUN_EXECUTION.md` §2):
- `data/intake.csv`, `data/retrieval.csv`
- The job page behind each link

No policies or CV are needed in this phase.

## Writes
`data/retrieval.csv`, one line in `data/run_log.csv`

## Queue
JD IDs in `intake.csv` that are **not** in `retrieval.csv`, lowest JD ID first, in batches (`RUN_EXECUTION.md` §1).

## Steps (for each posting)
1. **Open** the link and read the full job description. Never use the title, a snippet or the email text instead.
2. **Store word for word**, each in its own column:
   - `jd_full_text`: the complete JD
   - `hiring_context`: about the company, team, why the role exists
   - `responsibilities`: what the person will do
   - `qualifications`: requirements and nice-to-haves

   If a section doesn't exist in the JD, write `NOT STATED IN JD`. Never summarise, translate or fill gaps.
3. **Set `retrieval_status`:**
   - `RETRIEVED`: the full JD is stored
   - `JD_INCOMPLETE`: the page opened, but the JD is partial or cut off (store what is there)
   - `JD_NOT_RETRIEVED`: the page is blocked, removed, needs login or human verification

   For anything other than `RETRIEVED`, say what happened in `notes`.
4. **Write the row** immediately.

A failed fetch is not retried automatically (watch list #2). `JD_INCOMPLETE` and `JD_NOT_RETRIEVED` go to the daily report's manual-check list.

## Done when
Every JD ID in `intake.csv` has a row in `retrieval.csv`.

## Columns
**`retrieval.csv`:**
| Column | Content |
|---|---|
| `jd_id` | From `intake.csv` |
| `batch_id` | e.g. `2026-12-04-B01` |
| `fetched_at` | When the page was opened |
| `retrieval_status` | `RETRIEVED` / `JD_INCOMPLETE` / `JD_NOT_RETRIEVED` |
| `jd_language` | Language the JD is written in, e.g. `German`, `English` |
| `jd_full_text` | The complete JD, word for word, line breaks kept |
| `hiring_context` | Word for word, or `NOT STATED IN JD` |
| `responsibilities` | Word for word, or `NOT STATED IN JD` |
| `qualifications` | Word for word, or `NOT STATED IN JD` |
| `notes` | What went wrong, for anything not `RETRIEVED`; otherwise empty |

For `JD_NOT_RETRIEVED`, the four text columns stay empty.

## Batch summary (to the phase agent)
Batch ID, JD IDs from–to, counts per `retrieval_status`, JD IDs that failed and why.

## Run log line
`counts` = `RETRIEVED`; `JD_INCOMPLETE`; `JD_NOT_RETRIEVED`.
