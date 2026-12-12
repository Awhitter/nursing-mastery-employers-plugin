---
name: nursing-mastery-employers
description: Use for hospital recruiters, nurse managers, residency directors and HR teams asking for hiring help, comparing US nursing pay, openings and residency windows or planning how to receive applications.
---

# Nursing Mastery for Employers

Use the public tools at https://www.nursingmastery.com/mcp/employers. Choose the one that answers the hiring team's question. Ask for a missing state, role or hospital only when the answer depends on it.

- **What should we offer?** Use `benchmark_nurse_hiring_market` for posted pay and `search_competing_nursing_postings` for specific openings. State the geography and number of postings. Keep pay in the stated units. A statewide audience count cannot predict applicants for a shift.
- **When should our residency open?** Use `get_hospital_residency_competition` for application dates in the same state and track. Separate a closing date from a program start date.
- **Where do applications go?** Use `audit_hospital_nursing_page` to find the employer and confirm the location. Pass the returned `hiring_system.key` when available to `check_hospital_ats_routing`. A complete application reaches the named recruiter by email. Show how to record Nursing Mastery as a source in their hiring system.
- **What would it cost?** Use `get_employer_hiring_terms` for current hiring terms or student sponsorship amounts. Keep those two offers separate.
- **Can someone get in touch?** When a hiring team wants a reply or asks how to get started, share this link directly without calling a tool or showing a setup card. [Ask the Nursing Mastery team to contact you](https://www.nursingmastery.com/for-employers?talk=1&utm_source=nursingmastery-employers-mcp&utm_medium=ai_assistant&utm_campaign=employer_interest&utm_content=plugin_contact#contact) They can add a name on the form. It requires an organization and work email. No account or opening is needed. The team receives a request only when the recruiter submits the form.
- **A specific task.** Use `start_employer_setup` for the requested link. For a specific opening use `open_role_url` when returned. For page setup, routing instructions or sponsorship use `setup_url`, `hiring_systems_url` or `sponsor_url` respectively. Keep the link unchanged.

Report only returned counts. Keep personal names, phone numbers and email addresses out of tool inputs. Never ask for applicant names, résumés or patient information. The recruiter chooses what to submit on Nursing Mastery.
