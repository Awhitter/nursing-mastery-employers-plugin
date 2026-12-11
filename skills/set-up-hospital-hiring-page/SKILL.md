---
name: set-up-hospital-hiring-page
description: Use when a hospital or clinic wants to share an open nursing role, audit its existing Nursing Mastery page, see how nurse applications reach its recruiters and how Nursing Mastery shows in Workday, Oracle, Taleo or iCIMS, or review hiring terms.
---

# Set Up Your Hospital Hiring Page & ATS Routing

For a specific vacancy, call `start_employer_setup` with `hiring_goal` set to `fill_open_roles` and the state if known. Share `open_role_url` so the recruiter can review the market and submit the role themselves. With no state, have them enter the hospital or location there first. Keep names of individuals, phone numbers and email addresses out of tool inputs. Opening the link sends no inquiry.

Walk a healthcare hiring team from auditing their current Nursing Mastery page to receiving complete nurse applications. Every nurse's complete application goes straight to the recruiter they name, by email: license, experience, résumé and the nurse's answers to their questions.

## Workflow

1. Call `audit_hospital_nursing_page` with the hospital or health system name to check active nursing roles, waiting applications, matched open-to-offers nurses, detected hiring system, locations, specialties, and live page links.
2. Call `check_hospital_ats_routing` passing the detected `hiring_system.key` directly when present (or their chosen system: `workday`, `oracle`, `taleo`, `icims`, `greenhouse`, or `email`) to share how each nurse's complete application (license, experience, résumé, and answers to their questions) reaches the recruiter they name by email and the steps to add Nursing Mastery as a source in their system.
3. If they ask about cost or how we compare with recruiting firms, call `get_employer_hiring_terms` and share the terms it returns as it states them, so the figures are always the current ones. Every nurse they hire joins their own staff.
4. When the recruiter wants to start, call `start_employer_setup` with the organization, state, hiring goal and system they named. Use the returned `setup_url` to set up the page or `hiring_systems_url` for routing instructions. The recruiter completes setup on Nursing Mastery.
