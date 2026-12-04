# Phase C — Assess

Version: `phase-c-v1.0` (4 Dec 2026)

## Goal
For every retrieved JD: apply the knockout rules, and for those that pass, assess fit against the Master CV, with every judgment traceable to quoted JD and CV text.

## Reads
In addition to the common files (`RUN_EXECUTION.md` §2), at the start of every batch:
- `HARD_DISQUALIFIER_POLICY.md` (current version, v0.4)
- `CAPABILITY_FIT_POLICY.md` (current version, v0.4)
- Master CV
- `data/retrieval.csv` (the JDs of this batch only), `data/assessment.csv`

Never assess without both policies and the CV loaded. Never change a policy rule or threshold during a run.

## Writes
`data/assessment.csv`, `data/skill_map.csv`, `data/recall_impact_log.csv`, one line in `data/run_log.csv`

## Queue
JD IDs with `retrieval_status = RETRIEVED` that are **not** in `assessment.csv`, lowest JD ID first, in batches (`RUN_EXECUTION.md` §1).

`JD_INCOMPLETE` and `JD_NOT_RETRIEVED` vacancies **cannot proceed** and are never assessed.

## Steps (for each posting)

### 1. Knockout gate (always first, always complete)
- Evaluate **every** rule in the hard-disqualifier policy. Don't stop at the first Fail: record a state for every rule (`Pass` / `Fail` / `Unknown` / `Flag`).
- Only what the JD **states** can produce a `Fail`. Suspected but unstated → `Unknown` or `Flag`. Unsure between `Fail` and `Flag` → `Flag` (recall comes first).
- Quote the JD for every `Fail`, `Flag` and `Unknown`, with the rule and a short reason (policy §5).
- Any `Fail` → `hd_decision = Exclude`, `assessment_status = hd_excluded`. If the exclusion is under a rule listed in policy §3.9, add a row to `recall_impact_log.csv`. **Skip fit and go to 3. Write.**
- No `Fail` → `hd_decision = Proceed`.

### 2. Fit (only if `Proceed`)
Follow the capability-fit policy:
- **Step A (CV-blind):** problem statement, candidate profile, the five most critical hard skills, each with its JD quote.
- **Step B:** match each skill to CV evidence: state and ownership, with reasoning.
- **Step C (score and label):** the policy assigns this step to code; the model never chooses the label. Until that code exists, apply policy §6–7 mechanically to the recorded states, with no judgment of your own (open decision).
- **Step D (supporting detail):** industry/sector with its signal, and the reasoning trail.
- Write one row per skill to `skill_map.csv`.
- Set `assessment_status = fit_scored`.

### 3. Write
Write the posting's row to `assessment.csv` immediately.

## End-of-batch self-check (before the next batch)
For the rows just written:
- [ ] `hd_policy_version` is filled on every row; `fit_policy_version` on every `fit_scored` row.
- [ ] Every knockout rule has a state.
- [ ] Every `Fail` / `Flag` / `Unknown` has quoted evidence that the JD actually states.
- [ ] Fit data only on rows with `hd_decision = Proceed`; all fit columns empty on `hd_excluded` rows.
- [ ] Every `fit_scored` row has its skills in `skill_map.csv`, each with a JD quote.
- [ ] Every exclusion under a §3.9 rule is in `recall_impact_log.csv`.

If a check fails, redo those rows before the next batch.

## Columns

Allowed values come from the policies; where a column lists values, use exactly those.

**`assessment.csv`** (one row per JD ID):
| Column | Content |
|---|---|
| `jd_id`, `batch_id`, `assessed_at` | e.g. `N647`, `2026-12-04-C01`, time written |
| `hd_policy_version` | e.g. `hard-disqualifier-v0.4` |
| `hd_3_1a`, `hd_3_1b`, `hd_3_1c`, `hd_3_1d`, `hd_3_3`, `hd_3_4`, `hd_3_5`, `hd_3_6`, `hd_3_7`, `hd_3_8` | `Pass` / `Fail` / `Unknown` / `Flag`, one column per rule (follows the current policy's rule list; 3.2 is retired) |
| `hd_evidence` | One entry per Fail / Flag / Unknown: `[rule] [state]: "[JD quote]" — [short reason]`, separated by `; ` |
| `hd_decision` | `Exclude` / `Proceed` |
| `role_family` | Primary function as judged under rule 3.8, e.g. `Customer Success`, `Operations`, `PM/PO` |
| `assessment_status` | `hd_excluded` / `fit_scored` |
| `fit_policy_version` | e.g. `capability-fit-v0.4`; empty if excluded |
| `problem_statement` | "They need someone who … because …" |
| `candidate_profile` | The hiring manager's view of the ideal candidate |
| `insufficient_jd` | `true` / `false` |
| `industry` | e.g. `B2B SaaS – compliance automation` |
| `industry_signal` | `required` / `preferred` / `context_only` |
| `score`, `score_max` | Numbers, per policy §6 |
| `fit_label` | `Fit` / `Stretch` / `Not fit`, per policy §7 |
| `reasoning_trail` | One line per step, as in the policy §8 example |
| `notes` | Anything unusual; otherwise empty |

The fit columns (`fit_policy_version` to `reasoning_trail`) stay empty for `hd_excluded` rows.

**`skill_map.csv`** (one row per skill, up to five per JD ID):
| Column | Content |
|---|---|
| `jd_id`, `rank` | JD ID; `1`–`5`, most critical first |
| `skill` | Skill name with its material qualifiers |
| `category` | `tool` / `method` / `credential` |
| `jd_signal` | `required` / `preferred` / `responsibility` |
| `jd_quote` | Shortest sufficient JD wording |
| `jd_action`, `jd_object`, `jd_goal`, `jd_context` | JD side of the four-part breakdown |
| `cv_evidence` | CV item, employer or project, what was done and the result; empty if `Missing` |
| `cv_action`, `cv_object`, `cv_goal`, `cv_context` | CV side of the breakdown; empty if `Missing` |
| `state` | `Direct` / `Adjacent` / `Transferable` / `Missing` |
| `ownership` | `Owned` / `Contributed`; empty if `Missing` |
| `reasoning` | One or two sentences: which parts match and which shift |

**`recall_impact_log.csv`** (one row per triggering rule):
| Column | Content |
|---|---|
| `jd_id`, `batch_id` | |
| `rule` | e.g. `3.1(b)` |
| `evidence` | Quoted JD wording |
| `hd_policy_version` | e.g. `hard-disqualifier-v0.4` |

## Batch summary (to the phase agent)
Batch ID, JD IDs from–to, `hd_excluded` / `fit_scored` counts, exclusions per rule, fit labels, self-check result.

## Run log line
`counts` = `hd_excluded`; `fit_scored`; `Fit`; `Stretch`; `Not fit`.
