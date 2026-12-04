# Run Execution — How Every Run Works

Version: `run-execution-v2.0` (4 Dec 2026). Replaces `run-execution-v1.0`.
Applies to: every run of Phase A, B or C, scheduled or started by hand.

The goal, the non-negotiable rules and the file table are in `PROJECT_INSTRUCTIONS.md`. What each phase does is in its own file. This file defines how a run is carried out, for all phases.

---

## 1. Runs and batches

- A **run** is one start of a phase (scheduled, or by hand).
- **The phase is named in the prompt that starts the run** (e.g. "Run Phase B"). If no phase is named, stop and log it.
- A **batch** is up to 20 postings (Phases B and C).
- One run processes **everything waiting** in its phase's queue, batch after batch. The last batch can be smaller than 20.
  Example: 47 waiting → batches of 20, 20 and 7 in one run.
- Phase A has no batches: one run handles all new emails.

**Who does what (Phases B and C):**
- The **phase agent** reads the queue, hands each batch to a **batch sub-agent**, waits for its summary, then hands over the next batch. It holds only the short summaries, not the postings.
- Each **batch sub-agent** starts with a fresh context, reads the files in §2, processes its postings, and returns the batch summary defined in the phase file.
- Batches run one after another, never in parallel.

## 2. Read before working

At the start of every run (Phase A) and every batch (Phases B and C), read in full:
1. `PROJECT_INSTRUCTIONS.md`
2. This file
3. The phase's instruction file
4. The other files that phase file lists under "Reads"

Never work from memory of an earlier run or batch. If any of these files can't be read, stop and log it in the run log.

## 3. Check line

Start the output of every run and every batch with:

`Read: [files read] | Phase: [A/B/C] | Batch [batch_id]: JD IDs [from]–[to]`

Phase A uses its run ID and the number of emails instead of a batch and JD IDs.

## 4. IDs

- **Batch ID:** `YYYY-MM-DD-[phase][nn]`, e.g. `2026-12-04-C02`. Phase A uses the same format for its run, e.g. `2026-12-04-A01`.
- **JD ID:** `N` + number, continuing from the highest `N` number in the existing Excel and `intake.csv` (the existing Excel ends at N646, so the first new one is N647). Only Phase A assigns JD IDs.

## 5. Writing results

- Write each posting's (or email's) result **as soon as it is done**, never in bulk at the end of a batch or run.
- If a run stops, nothing written is lost. The next run continues with whatever is still in the queue.

### CSV format (all working files)

| Point | Rule |
|---|---|
| Encoding | UTF-8 |
| Separator | Comma. Any value containing a comma, quote or line break is wrapped in double quotes (a quote inside is written as `""`) |
| Header | First row = column names, exactly as listed in the phase file, in that order |
| Dates and times | `YYYY-MM-DD` and `YYYY-MM-DD HH:MM` (local time) |
| Empty value | Leave empty. `NOT STATED IN JD` only for a missing JD section |
| Several values in one cell | Separated by `; ` |
| Appending | Add rows at the end; never rewrite, reorder or delete rows. Only exception: `also_seen_on` in `intake.csv` |
| New file | If a working file doesn't exist yet, create it with the header row |

## 6. No questions during a run

Runs may be unattended. If something about a posting is unclear or blocked, record it in the row's `notes` and move on. Problems that need the candidate go to the daily report's manual-check list.

## 7. Run log

At the end of every run, append one line to `data/run_log.csv`:

| Column | Content |
|---|---|
| `run_id` | e.g. `2026-12-04-B01` |
| `phase` | `A` / `B` / `C` |
| `started_at`, `ended_at` | Timestamps |
| `batch_ids` | Batches done in this run (Phase A: empty) |
| `jd_id_from`, `jd_id_to` | Range processed (Phase A: JD IDs registered) |
| `processed` | Number done in this run (Phase A: emails) |
| `remaining` | Number still waiting in this phase's queue |
| `counts` | Per status, as listed in the phase file's "Run log line", e.g. `RETRIEVED 18; JD_NOT_RETRIEVED 2` |
| `issues` | Anything unusual, incl. stops and their reason |

## 8. Daily report

The last run of the day (Phase C, 19:00) ends with the daily report, covering all phases since the previous report. Build it from the working files and the run log, not from memory:
- **Intake:** emails processed; vacancies seen; new registered; duplicates by type
- **Retrieval:** counts per status
- **Assessment:** `hd_excluded` / `fit_scored`; exclusions per rule; fit labels
- **Needs manual check:** every `JD_INCOMPLETE` and `JD_NOT_RETRIEVED` vacancy, with link
- **Still waiting:** queue size per phase
- **Problems:** issues from the run log
