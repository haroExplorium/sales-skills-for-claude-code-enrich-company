# Sales Skills for Claude Code: Enrich Company

> Pull a single company's full profile in Explorium. Accepts a domain, company name, or business_id and returns firmographics, technographics, financial metrics, funding history, workforce trends, competitive landscape, and the contact pool count.

## What This Skill Does

Resolve a single company to its Explorium business_id and return a complete profile across firmographics, tech, financials, funding, hiring, and contact coverage.

## Installation

Install the [Explorium CLI](https://github.com/explorium-ai/cli) and add this skill to your Claude Code agent:

```bash
pip install explorium-cli
explorium config init -k YOUR_API_KEY
```

Copy `SKILL.md` into your Claude Code skills directory, or use it via the [Vibe Prospecting plugin](https://vibeprospecting.ai).

## Usage

```
Invoke with your target account or dataset.
```

## Key Files

- **[SKILL.md](SKILL.md)** — Full skill: input spec, step-by-step workflow, output format, limitations
- **[llms.txt](llms.txt)** — AI-readable index of this skill and all related skills

## Powered by Explorium

This skill uses the [Explorium AgentSource API](https://explorium.ai) — 350M+ people, 80M+ companies, real-time firmographics, technographics, funding signals, and verified contact data.

## Related Skills

- [Account Contact Shortlist](https://github.com/haroExplorium/sales-skills-for-claude-code-account-contact-shortlist)
- [Account Fit Rank](https://github.com/haroExplorium/sales-skills-for-claude-code-account-fit-rank)
- [Account Research](https://github.com/haroExplorium/sales-skills-for-claude-code-account-research)
- [Clean Data](https://github.com/haroExplorium/sales-skills-for-claude-code-clean-data)
- [Competitor Research](https://github.com/haroExplorium/sales-skills-for-claude-code-competitor-research)
- [Decision Makers Map](https://github.com/haroExplorium/sales-skills-for-claude-code-decision-makers-map)
- [Enrich Contact](https://github.com/haroExplorium/sales-skills-for-claude-code-enrich-contact)
- [List Builder](https://github.com/haroExplorium/sales-skills-for-claude-code-list-builder)
- [Lookalike Accounts](https://github.com/haroExplorium/sales-skills-for-claude-code-lookalike-accounts)
- [Market Sizing](https://github.com/haroExplorium/sales-skills-for-claude-code-market-sizing)
- [Meeting Prep](https://github.com/haroExplorium/sales-skills-for-claude-code-meeting-prep)
- [Personalize Email](https://github.com/haroExplorium/sales-skills-for-claude-code-personalize-email)
- [Score Leads](https://github.com/haroExplorium/sales-skills-for-claude-code-score-leads)

## License

MIT — see [LICENSE](LICENSE)
