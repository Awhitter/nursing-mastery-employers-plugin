---
name: benchmark-local-nurse-pay
description: Use when a hospital recruiter, CNO, or HR leader asks what competing employers are posting for RN, LPN/LVN, CNA, NP, CRNA, or CNM pay, sign-on bonuses, and local residency competition in a US state or specialty.
---

# Benchmark Local Nurse Hiring Markets

Help hospital recruiting teams compare posted nurse pay, live competing postings, and local residency windows using real Nursing Mastery figures.

## Workflow

1. Call `benchmark_nurse_hiring_market` with the team's state and clinical specialty (or license band: `rn`, `lpn`, `cna`, `np`, `crna`, `cnm`).
2. Call `search_competing_nursing_postings` for the same state, city, specialty, or license band (`rn`, `lpn`, `cna`, `np`, `crna`, `cnm`) so the recruiter can inspect real competing job postings, shifts, and posted ranges.
3. If the team is also hiring new graduates or planning a residency cohort, call `get_hospital_residency_competition` for the same state (and optional `track`: `rn_residency`, `np_fellowship`, or `pn_residency`) to show rival application windows and local graduating nurse demand.
4. Summarize median posted annual pay, the 25th to 75th percentile band, hourly median, sign-on bonus median, active competing role count, and active nurses in the state (when returned, citing its basis) clearly. Report unstated or omitted fields plainly without guessing.
5. When the recruiter wants to review their own openings, share the returned `setup_url`. A statewide audience count describes that state. It does not tell you how many nurses would accept a particular shift.
