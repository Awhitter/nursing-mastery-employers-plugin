---
name: benchmark-local-nurse-pay
description: Use when a healthcare recruiter, CNO, or compensation team wants to benchmark local RN, LPN/LVN, NP, CRNA, or CNM posted pay and competing hospital job postings before opening requisitions or setting unit offers.
---

# Benchmark Local Nurse Pay & Competing Postings

Give hospital hiring teams real posted local pay ranges and competing openings so requisitions launch competitively on day one.

## Workflow

1. Call `benchmark_nurse_hiring_market` with the hospital's state, specialty (such as `icu`, `er`, `med-surg`, `labor-and-delivery`, `or`, `telemetry`, `home-health`), and license (`rn`, `lpn`, `np`, `crna`, `cnm`).
2. Call `search_competing_nursing_postings` for the same metro and specialty to show 3 to 5 live competing postings with stated hourly or annual pay, shifts, and new-grad openness.
3. Summarize the local p25, median, and p75 annual range, hourly median, sign-on bonus median, and how competing units are structuring shifts and new-grad eligibility.
4. If the hiring team named their hospital, also call `audit_hospital_nursing_page` so they see how their open roles currently appear to nurses alongside local competitors, and share `setup_url` (`https://www.nursingmastery.com/for-employers/start`) so they can set up their employer page.
