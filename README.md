# Nursing Mastery for Employers

For hospital recruiters, nurse managers and HR teams. Ask your AI assistant what other hospitals are posting for nurses, which residencies close soon, or how nurses' applications reach your team. It answers from **Nursing Mastery** (`nursingmastery.com`), where nurses look for their next job.

- “What are other Illinois hospitals offering ICU nurses?”
- “Which RN residencies around Des Moines close this month?”
- “I have an open nursing role in Iowa. Where can I share it?”
- “We use Workday. How do nurses’ applications reach us?”

Hiring for nights? [Ask the Nursing Mastery team how to reach RNs near you](https://www.nursingmastery.com/for-employers?talk=1&utm_source=nursingmastery-employers-mcp&utm_medium=referral&utm_campaign=employer_interest&utm_content=github_readme#contact). Leave your work email and we’ll reply. You don’t need an account or a job posting.

## What a hiring team sees

Asked “What are other Illinois hospitals offering ICU nurses?”, the assistant answers from the pay that current postings state:

<img src="docs/screenshots/pay-in-your-state.png" alt="Nursing Mastery card for ICU pay in Illinois: a $98,790 median, the 25th to 75th percentile range, and 468 competing open roles" width="560">

Follow up with “Show me the night shift ones” and it lists the postings themselves.

## How applications reach you

We can file nurses’ applications in your own hiring system, such as Workday, Oracle, Taleo, iCIMS, UKG or Greenhouse, and our team sets that up with you. The recruiter you name also gets each complete application by email: license, experience, résumé and the nurse’s answers to your questions.

Ask about your system and the assistant shows what your admin sets up. This is the answer for Workday:

<img src="docs/screenshots/workday-setup.png" alt="Nursing Mastery card for Workday with the agency name, the email address to use and five setup steps for the admin" width="480">

[Set up your hospital page](https://www.nursingmastery.com/for-employers/start) · [Steps for every hiring system](https://www.nursingmastery.com/for-employers/hiring-systems) · [Sponsor graduating nurses](https://www.nursingmastery.com/for-employers/sponsor)

## Add it

No sign-in needed.

**Claude:** open [Nursing Mastery for Employers in the Claude directory](https://claude.ai/directory/nursing-mastery-employers) and choose **Connect**. In a chat, choose **+**, then **Connectors**, and turn it on. In Claude Code:

```bash
claude mcp add --transport http nursing-mastery-employers https://www.nursingmastery.com/mcp/employers
```

**ChatGPT:** on a work or school plan, add the address `https://www.nursingmastery.com/mcp/employers` by hand. The [setup guide](https://www.nursingmastery.com/ai-assistants#employers) has each step.

**Cursor, VS Code and other MCP clients:**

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

**Skills** (`skills.sh`): `npx skills add Awhitter/nursing-mastery-employers-plugin` installs four short guides that tell the assistant which tool fits which question:

- `nursing-mastery-employers`: picks the right tool for any hiring question
- `benchmark-local-nurse-pay`: posted pay, competing openings and residency dates near you
- `set-up-hospital-hiring-page`: your openings on Nursing Mastery and how applications reach your team
- `sponsor-graduating-nurses`: local residency deadlines and sponsoring a group of graduating nurses

The same guides install as a Claude Code plugin, which also connects the tools:

```bash
claude plugin marketplace add Awhitter/nursing-mastery-employers-plugin
claude plugin install nursing-mastery-employers@nursing-mastery-employers
```

## Looking for a nursing job?

The [Nursing Mastery plugin for nurses](https://github.com/Awhitter/nursing-mastery-plugin) finds jobs, checks pay, tailors a résumé to a posting and helps you prepare for interviews.

## What is in this repository

This repository mirrors the package kept in the Nursing Mastery app repository (`integrations/chatgpt-employers-plugin/`), which is the one to edit. `plugin.json`, `mcp.json`, `assets/` and `skills/` are the ChatGPT app package; `.claude-plugin/` and `.mcp.json` make the same folder a Claude plugin; `server.json` is the Official MCP Registry entry (`com.nursingmastery/employers`). The README and the `nursing-mastery-employers` skill are kept here.

## License

[MIT](LICENSE)
