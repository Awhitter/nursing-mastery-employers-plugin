---
name: set-up-hospital-hiring-page
description: Use when a hospital or clinic wants to hear from the Nursing Mastery team, share an open nursing role, review a hospital page or hiring terms, check application routing or set up hiring.
---

# Help a hiring team take its next step

**Request a reply.** If a recruiter asks to talk to the team or wants help getting started, share this link directly without calling a tool or showing a setup card. [Ask the Nursing Mastery team to contact you](https://www.nursingmastery.com/for-employers?talk=1&utm_source=nursingmastery-employers-mcp&utm_medium=ai_assistant&utm_campaign=employer_interest&utm_content=plugin_contact#contact) The recruiter can add their name on the form, which requires an organization and work email. No account, vacancy or hiring system is needed. The recruiter must submit the form to request a reply. Opening a link sends nothing.

**Share an opening.** For a specific vacancy, call `start_employer_setup` with `hiring_goal` set to `fill_open_roles` and the state if known. Share `open_role_url` so the recruiter can review the market and submit the role themselves. With no state, have them enter the hospital or location there first.

Keep personal contact details on the site. Never request or pass an individual's name, phone or email to these tools.

## Page and routing questions

Answer the question asked. Use these options independently.

1. Call `audit_hospital_nursing_page` with the hospital or health system name to check active nursing roles, waiting applications, matched open-to-offers nurses, detected hiring system, locations, specialties, and live page links.
2. Call `check_hospital_ats_routing` passing the detected `hiring_system.key` directly when present (or their chosen system: `workday`, `oracle`, `taleo`, `icims`, `greenhouse`, or `email`) to share how each nurse's complete application (license, experience, résumé, and answers to their questions) reaches the recruiter they name by email and the steps to add Nursing Mastery as a source in their system.
3. If they ask about cost or how we compare with recruiting firms, call `get_employer_hiring_terms` and share the terms it returns as it states them, so the figures are always the current ones. Every nurse they hire joins their own staff.
4. When the recruiter asks to set up a page or connect their hiring system, call `start_employer_setup` with the organization, state, hiring goal and system they named. Use the returned `setup_url` to set up the page or `hiring_systems_url` for routing instructions. The recruiter completes setup on Nursing Mastery.
