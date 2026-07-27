<h1 align="center">Sales Skills for Claude Code: Enrich Company</h1>

<p align="center">
  <strong>Pull a single company's full profile in Explorium. Accepts a domain, company name, or business_id and returns firmographics, technographics, financial metrics, funding history, workforce trends, competitive landscape, and the contact pool count.</strong>
</p>

---

## Overview

Drop this skill into Claude Code and your AI agent gains the ability to resolve a single company to its explorium business_id and return a complete profile across firmographics, tech, financials, funding, hiring, and contact coverage.

This skill is part of a 14-skill series covering the full B2B sales workflow, powered by the [Explorium AgentSource API](https://explorium.ai) — 350M+ people, 80M+ companies, real-time firmographics, technographics, funding signals, and verified contact data.

## Repository structure

```
.
├── SKILL.md     # Full skill definition — input, workflow, output format, limitations
├── llms.txt     # AI-readable summary of this skill and the full series
└── README.md
```

## Installation

### Claude Code

```bash
/plugin marketplace add https://github.com/explorium-ai/Agent-skills
```

### Cursor / Windsurf / any agent that reads Markdown

Point your agent at `SKILL.md` for the full skill instructions.

## Usage

```
Invoke with your target account or dataset.
```

## Related skills in this series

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

MIT
