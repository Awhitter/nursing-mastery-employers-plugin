---
name: set-up-hospital-hiring-page
description: Use when a hospital recruiter, talent acquisition leader, or rural HR director wants to inspect their hospital's Nursing Mastery profile, check waiting nurse applications and matched open-to-offers nurses, see how nurse applications are delivered into Workday, Oracle, Taleo, iCIMS, or email, and set up their employer page.
---

# Audit & Set Up a Hospital Hiring Page

Help hospital recruiters preview their live Nursing Mastery footprint and put nurse applications directly into their existing hiring workflow.

## Workflow

1. Call `audit_hospital_nursing_page` using the hospital or health system's name or slug to display their active open nursing roles, live `applications_waiting` and `open_to_offers_matched` counts (when returned; omit when null), detected `hiring_system`, specialties, locations, and public profile URL.
2. Call `check_hospital_ats_routing` by auto-chaining the detected `hiring_system.key` directly when present (without making the recruiter guess their ATS), or pass their chosen system (`workday`, `oracle`, `taleo`, `icims`, `greenhouse`, or `email`), so they see exact steps for how we put each nurse's application directly into their hiring system or recruiting inbox.
3. If they ask about cost or agency comparisons, call `get_employer_hiring_terms` to share the standard offer (nothing until the nurse has stayed three months, then 5% of first-year salary, and 5% more at one year) and confirm Nursing Mastery is not a staffing agency.
4. Call `start_employer_setup` with their organization name, state, and detected `hiring_system.key` (or chosen hiring system) to produce a crisp checklist and direct links to set up their employer page (`https://www.nursingmastery.com/for-employers/start`) or talk with the Nursing Mastery employer team (`https://www.nursingmastery.com/for-employers#contact`).
