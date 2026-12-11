---
name: sponsor-graduating-nurses
description: Use when a hospital residency director, nurse recruiter, or health system wants to inspect competing local nurse residency windows and build an early new-grad pipeline by sponsoring graduating nursing students.
---

# Sponsor Graduating Nursing Students

Help residency directors and hospital recruiting leaders compare competing local residency deadlines and plan a turnkey graduating student cohort ahead of spring or fall graduation.

## Workflow

1. Call `get_hospital_residency_competition` for their state (and optional `city`, `track`: `rn_residency`, `np_fellowship`, or `pn_residency`, or `closing_soon`) to show competing residency application windows, closing-soon deadlines, typical program length, and local graduating nurse demand (when returned, citing its basis).
2. Call `get_employer_hiring_terms` with the cohort size they are considering (`25`, `50`, or `125` students) and read the current per-student and cohort totals directly from `sponsor_cohorts` (including full credit toward their first permanent hire fee) alongside every included deliverable.
3. Optionally call `benchmark_nurse_hiring_market` for their state so they can calibrate new-grad pay alongside their residency offer.
4. Call `start_employer_setup` with `hiring_goal: "sponsor_students"` and share the returned `sponsor_url` for cohort details or `setup_url` to get started.
