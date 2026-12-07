# Nursing Mastery for Employers Plugin & Skills

Connect Claude, ChatGPT, Cursor, or any MCP assistant to **Nursing Mastery for Employers** (`nursingmastery.com/for-employers`) to benchmark live local nurse pay and active state nurse supply, inspect competing postings, audit your hospital's Nursing Mastery page (open roles, waiting applications, matched open-to-offers nurses, and detected hiring system), route nurse applications into Workday, Oracle, Taleo, iCIMS, or email, and compare transparent retention-based hiring terms across **6 live MCP tools**.

Built by Higher Learning Technologies (the team behind NCLEX Mastery, trusted by 4M+ nursing students and nurses).

- **Employer MCP Server (6 tools, instant access):** `https://www.nursingmastery.com/mcp/employers`
- **Setup Guide:** https://www.nursingmastery.com/ai-assistants#employers
- **Employer Hub:** https://www.nursingmastery.com/for-employers
- **Set Up Your Employer Page:** https://www.nursingmastery.com/for-employers/start
- **Sponsor Graduating Nursing Students:** https://www.nursingmastery.com/for-employers/sponsor

## How Nursing Mastery Works for Hospitals and Clinics

- **We are not a staffing agency.**
- **Retention-based hiring terms:** You pay nothing until your nurse has stayed three months. Then 5% of first-year salary, and 5% more at one year.
- **Direct hiring-system delivery:** We put each nurse's application directly into your Workday, Oracle, Taleo, iCIMS, or recruiting inbox.
- **Sponsor-a-Student cohorts:** Reach graduating nursing students 90 days before graduation inside NCLEX Mastery Pro (cohorts of 25, 50, or 125 graduating students — pull current per-student and cohort pricing live via `get_employer_hiring_terms`, including Mastery Pro access, a hospital sponsor badge in the study flow, a hosted residency Q&A, and priority interviews).

## Install Employer Recruiting Skills (`skills.sh`)

```bash
npx skills add Awhitter/nursing-mastery-employers-plugin
```

Four focused skills built for hospital recruiters, nurse managers, CNOs, residency directors, and rural HR leads:

- `nursing-mastery-employers` — Complete routing across all 6 live employer recruiting MCP tools.
- `benchmark-local-nurse-pay` — Pull live local posted RN, LPN/LVN, CNA, NP, CRNA, and CNM pay bands, privacy-safe active state nurse supply, and competing open roles before opening a req or building a residency offer.
- `set-up-hospital-hiring-page` — Audit your hospital's Nursing Mastery page (open roles, waiting applications, matched open-to-offers nurses, and detected hiring system), auto-chain Workday/Oracle/Taleo/iCIMS application delivery steps, and set up your employer page.
- `sponsor-graduating-nurses` — Model retention-based hiring fees vs staffing agencies and plan a Sponsor-a-Student residency cohort before spring or fall graduation.

## Connect in Claude

1. Open [Claude Connectors](https://claude.ai/settings/connectors).
2. Choose **+ Add** -> **Add custom connector**.
3. Name it **Nursing Mastery for Employers** and paste `https://www.nursingmastery.com/mcp/employers`.

For Claude Code:
```bash
claude mcp add --transport http nursing-mastery-employers https://www.nursingmastery.com/mcp/employers
```

## Connect in ChatGPT, Cursor, or VS Code

```json
{
  "mcpServers": {
    "nursing-mastery-employers": {
      "type": "http",
      "url": "https://www.nursingmastery.com/mcp/employers"
    }
  }
}
```

## Looking for a Nursing Job?

Use the companion Nurse Career Plugin at https://github.com/Awhitter/nursing-mastery-plugin (33 live tools for searching 227,000+ US nursing jobs, pay benchmarks, career tools, and a personal Career Locker).

## License

Released under the [MIT License](LICENSE).
