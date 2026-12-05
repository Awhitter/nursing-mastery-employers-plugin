---
name: set-up-hospital-hiring-page
description: Use when a hospital recruiter, talent acquisition leader, or rural HR director wants to inspect their hospital's Nursing Mastery profile, see how nurse applications are delivered into Workday, Oracle, Taleo, iCIMS, or email, and set up their employer page.
---

# Audit & Set Up a Hospital Hiring Page

Help hospital recruiters preview their live Nursing Mastery footprint and route nurse applications directly into their existing hiring workflow.

## Workflow

1. Call `audit_hospital_nursing_page` using the hospital or health system's name or slug to display their current open role count, specialties, locations, and public profile URL.
2. Ask or check which hiring system they use, then call `check_hospital_ats_routing` (`workday`, `oracle`, `taleo`, `icims`, `greenhouse`, or `email`) so they see exactly how we put each nurse's application directly into their hiring system or recruiting inbox.
3. Call `start_employer_setup` with their organization name, state, and hiring system to produce a crisp checklist and direct links to set up their employer page (`/for-employers/start`) or talk with the Nursing Mastery employer team (`/for-employers#contact`).
