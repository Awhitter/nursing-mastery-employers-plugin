---
name: benchmark-local-nurse-pay
description: Use when a healthcare recruiter, CNO, or compensation team wants to benchmark local RN, LPN/LVN, CNA, NP, CRNA, or CNM posted pay, active state nurse supply, and competing hospital job postings before opening requisitions or setting unit offers.
---

# Benchmark Local Nurse Pay & Competing Postings

Give hospital hiring teams real posted local pay ranges, active state nurse supply, and competing openings so requisitions launch competitively on day one.

## Workflow

1. Call `benchmark_nurse_hiring_market` with the hospital's state and clinical specialty (such as `icu`, `er`, `med-surg`, `labor-and-delivery`, `or`, `telemetry`, `home-health`) or license (`rn`, `lpn`, `cna`, `np`, `crna`, `cnm`).
2. Call `search_competing_nursing_postings` for the same metro and specialty to show 3 to 5 live competing postings with stated hourly or annual pay, shifts, and new-grad openness.
3. Summarize the local p25, median, and p75 annual range, hourly median, sign-on bonus median, active competing role count, and `active_nurses_in_state` (active Nursing Mastery nurses in that state when returned above the privacy floor, citing its `basis` and stage breakdown when present), plus how competing units structure shifts and new-grad eligibility. Report unstated or omitted fields plainly without guessing.
4. If the hiring team named their hospital, also call `audit_hospital_nursing_page` so they see how their open roles currently appear to nurses alongside local competitors, and share `setup_url` (`https://www.nursingmastery.com/for-employers/start`) so they can set up their employer page.
