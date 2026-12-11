---
name: nursing-mastery-employers
description: Use for hospital recruiters, nurse managers, residency directors and HR teams comparing US nursing pay, openings and residency windows or planning how to receive applications.
---

# Nursing Mastery for Employers

Use the public tools at https://www.nursingmastery.com/mcp/employers. Choose the one that answers the hiring team's question. Ask for a missing state, role or hospital only when the answer depends on it.

- **What should we offer?** Use `benchmark_nurse_hiring_market` for posted pay and `search_competing_nursing_postings` for specific openings. State the geography and number of postings. Keep pay in the stated units. A statewide audience count cannot predict applicants for a shift.
- **When should our residency open?** Use `get_hospital_residency_competition` for application dates in the same state and track. Separate a closing date from a program start date.
- **Where do applications go?** Use `audit_hospital_nursing_page` to find the employer and confirm the location. Pass the returned `hiring_system.key` when available to `check_hospital_ats_routing`. A complete application reaches the named recruiter by email. Show how to record Nursing Mastery as a source in their hiring system.
- **What would it cost?** Use `get_employer_hiring_terms` for current hiring terms or student sponsorship amounts. Keep those two offers separate.
- **How do we start?** Use `start_employer_setup` to show the next step. For a specific opening, use `open_role_url` when returned so the recruiter can decide what to share on the site. Otherwise share the relevant returned `setup_url`, `hiring_systems_url` or `sponsor_url` unchanged.

Report only returned counts. Never ask for applicant names, résumés or patient information. The tools give information and links. The recruiter completes any setup on Nursing Mastery.
