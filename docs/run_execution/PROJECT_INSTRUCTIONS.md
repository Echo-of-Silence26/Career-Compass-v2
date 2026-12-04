# Job Alert Screening — Project Instructions

Version: `project-instructions-v2.0` (4 Dec 2026)

## Goal
Reduce the candidate's manual review time on new job postings, so the candidate can focus on the jobs with a good fit.

## How the work is organised
The work runs in three independent phases. Each phase has its own instruction file and owns its own working files.

| Phase | Purpose | Instruction file | Schedule |
|---|---|---|---|
| A — Intake | Turn new job-alert emails into a clean list of unique vacancies | `PHASE_A_INTAKE.md` | 07:00, 12:00, 17:00 |
| B — Fetch | Store the full job description of each vacancy, word for word | `PHASE_B_FETCH.md` | 08:00, 13:00, 18:00 |
| C — Assess | Apply the knockout rules, then assess fit against the Master CV | `PHASE_C_ASSESS.md` | 09:00, 14:00, 19:00 |

How every run works (runs and batches, which files to read, IDs, writing, logging, the daily report) is defined in `RUN_EXECUTION.md`.

## Non-negotiable rules
1. **Full JD only.** Every vacancy is judged on its complete job description. Never judge by job title, snippet or email summary.
2. **No assumptions.** Do not infer requirements the JD doesn't state. Every knockout quotes the JD text it is based on.
3. **Verbatim storage.** Copy JD text word for word. If a section doesn't exist in the JD, write `NOT STATED IN JD`. Never summarize or fill gaps.
4. **Batch limit.** Phases B and C process at most 20 vacancies per batch.
5. **Stop, don't shortcut.** If a run can't finish (capacity, missing file, tool failure), stop, keep all completed results, and log how many are done and how many remain. Never simplify or skip a step or a rule to finish faster.
6. **Stay in your lane.** A phase writes only its own files (table below). The existing assessment Excel is read only: never edit, reformat or overwrite it.

## Files
All working files are CSV, in `data/`, linked by **JD ID**.

| File | Role | Written by |
|---|---|---|
| `PROJECT_INSTRUCTIONS.md` | Goal, rules, overview | — (read) |
| `RUN_EXECUTION.md` | How every run works | — (read) |
| `PHASE_A_INTAKE.md`, `PHASE_B_FETCH.md`, `PHASE_C_ASSESS.md` | How each phase works | — (read) |
| `HARD_DISQUALIFIER_POLICY.md` (v0.4) | Knockout rules | — (read, Phase C) |
| `CAPABILITY_FIT_POLICY.md` (v0.4) | Fit rules | — (read, Phase C) |
| Master CV `[FILE TBD]` | The candidate's profile for fit | — (read, Phase C) |
| `Job_Alert_Assessment_2026-11-05.xlsx` | Earlier postings and their JD IDs | Nobody — read only |
| `data/processed_emails.csv` | Emails already handled | Phase A |
| `data/alerts_raw.csv` | Every vacancy seen in every email, with its de-duplication result | Phase A |
| `data/intake.csv` | Unique vacancies, one row per JD ID | Phase A |
| `data/retrieval.csv` | Verbatim JD text and retrieval status | Phase B |
| `data/assessment.csv` | Knockout and fit result, one row per JD ID | Phase C |
| `data/skill_map.csv` | Fit evidence, one row per skill | Phase C |
| `data/recall_impact_log.csv` | Exclusions to review for lost good jobs | Phase C |
| `data/run_log.csv` | One line per run | All phases (append only) |
| `WATCH_LIST.md` | Possible problems, fixed only when they happen often | The candidate |

## Statuses (overview)
- **De-duplication** (`alerts_raw.csv`): `NEW` / `DUP_EXISTING` / `DUP_CROSS_PLATFORM`
- **Retrieval** (`retrieval.csv`): `RETRIEVED` / `JD_INCOMPLETE` / `JD_NOT_RETRIEVED`
- **Assessment** (`assessment.csv`): `hd_excluded` / `fit_scored`

The phase files define each status. Never claim 100% completion unless every registered vacancy has a final status.

## Open decisions
- Handling of legacy rows (re-assess all / only rejected / none): TBD.
- Fit score and label: the fit policy (§9) says code derives them; until there is code, Phase C applies §6–7 mechanically. TBD.
- Master CV file and `data/` location: TBD.
