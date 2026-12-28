---
name: set-up-hospital-hiring-page
description: Use when a hospital or clinic wants to hear from the Nursing Mastery team, share an open nursing role, review a hospital page or hiring terms, check application routing or set up hiring.
---

# Help a hiring team take its next step

**Request a reply.** If a recruiter asks to talk to the team or wants help getting started, call `start_employer_setup` and share its `contact_url` (or, if the tool cannot be reached, [Ask the Nursing Mastery team to contact you](https://www.nursingmastery.com/for-employers?talk=1&utm_source=nursingmastery-employers-mcp&utm_medium=ai_assistant&utm_campaign=employer_interest&utm_content=plugin_contact#contact)). Ask the recruiter to enter their work email on the site. They can add their name. The team receives the request when the recruiter submits the form. No account or job posting is needed.

**Share an opening.** For a specific vacancy, call `start_employer_setup` with `hiring_goal` set to `fill_open_roles` and the state if known. Share `open_role_url` so the recruiter can review the market and submit the role themselves. With no state, have them enter the hospital or location there first.

Keep personal contact details on the site. Never request or pass an individual's name, phone or email to these tools.

## Page and routing questions

Answer the question asked. Use these options independently.

1. Call `audit_hospital_nursing_page` with the hospital or health system name to check active nursing roles, waiting applications, matched open-to-offers nurses, detected hiring system, locations, specialties, and live page links.
2. Call `check_hospital_ats_routing` passing the detected `hiring_system.key` directly when present (or their chosen system: `workday`, `oracle`, `taleo`, `icims`, `ukg`, `greenhouse`, or `email`). Lead with their own hiring system: we can file nurses' applications there, and our team sets that up with them. The recruiter they name also gets each complete application by email (license, experience, résumé, and answers to their questions). Then share the steps the tool returns: what their admin sets up in Workday, Oracle, Taleo, iCIMS, UKG or Greenhouse, or how to pick a recruiting inbox for any other system.
3. If they ask about cost or how we compare with recruiting firms, call `get_employer_hiring_terms` and share the terms it returns as it states them, so the figures are always the current ones. Every nurse they hire joins their own staff.
4. When the recruiter asks to set up a page or connect their hiring system, call `start_employer_setup` with the organization, state, hiring goal and system they named. Use the returned `setup_url` to set up the page or `hiring_systems_url` for routing instructions. The recruiter completes setup on Nursing Mastery.
