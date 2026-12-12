# Nursing Mastery for Employers

See how your nursing openings compare with nearby hospitals. Ask about posted pay, competing shifts or residency deadlines, then check where your applications go.

- “What are other Iowa hospitals offering ICU nurses?”
- “Which RN residencies around Des Moines close this month?”
- “I have an open nursing role in Iowa. Where can I share it?”
- “We use Workday. Where will a nurse’s résumé arrive?”

Hiring for nights? [Ask the Nursing Mastery team how to reach RNs near you](https://www.nursingmastery.com/for-employers?talk=1&utm_source=nursingmastery-employers-mcp&utm_medium=referral&utm_campaign=employer_interest&utm_content=github_readme#contact). Enter your work email and add your name if you’d like. Submit the form to request a reply. No account or job posting required.

A nurse’s complete application goes to the recruiter you name by email. Your assistant can show you how to add Nursing Mastery as a source in your hiring system. It can also look up current hiring terms or sponsorship options for graduating nurses.

[Set up your hospital page](https://www.nursingmastery.com/for-employers/start) · [Plan a sponsored cohort](https://www.nursingmastery.com/for-employers/sponsor) · [Connection guide](https://www.nursingmastery.com/ai-assistants#employers)

## Connect the seven public tools

Use `https://www.nursingmastery.com/mcp/employers` in an assistant that supports remote MCP. No sign-in required. The assistant provides information and links. You choose whether to request a reply, submit a role or set up a page on Nursing Mastery.

[Watch five recruiting questions answered with the public tools](https://res.cloudinary.com/hlt-media/video/upload/v1797029128/nursing-mastery/chatgpt/nursing-mastery-employers-review-v1.3.1.mp4).

## Install Employer Recruiting Skills (`skills.sh`)

```bash
npx skills add Awhitter/nursing-mastery-employers-plugin
```

- `nursing-mastery-employers` picks the tool for a recruiting question.
- `benchmark-local-nurse-pay` compares posted pay, shifts and residency application windows.
- `set-up-hospital-hiring-page` checks your public openings and how applications reach your team.
- `sponsor-graduating-nurses` compares local deadlines and current sponsorship options.

## Connect in Claude

1. Open [Claude Connectors](https://claude.ai/settings/connectors).
2. Choose **+ Add** -> **Add custom connector**.
3. Name it **Nursing Mastery for Employers** and paste `https://www.nursingmastery.com/mcp/employers`.

For Claude Code:
```bash
claude mcp add --transport http nursing-mastery-employers https://www.nursingmastery.com/mcp/employers
```

## Connect in Cursor or VS Code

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

The [Nursing Mastery career plugin](https://github.com/Awhitter/nursing-mastery-plugin) helps nurses find jobs, check pay, tailor a résumé and prepare for interviews. It offers 22 public tools and 14 more with a free nurse account.

## License

Released under the [MIT License](LICENSE).
