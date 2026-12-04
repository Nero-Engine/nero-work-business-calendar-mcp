# Nero Work Business Calendar

[![Nero Work Business Calendar MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/nero-work-business-calendar/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/nero-work-business-calendar)

One free compliance calendar for any UK business: 21 business types, the employer, company and premises duties that apply, Companies House filing dates read live, and every due trade check ready to book on Nero Work.

**Endpoint:** `https://nero-work-business-calendar.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://nero-work-business-calendar.nerolabs.workers.dev/docs
**Privacy:** https://nero-work-business-calendar.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Nero Work Business Calendar can do. Lists Nero Work Business Calendar's tools, the rules topics, the checklists, the live sources and what it deliberately does not do. |
| `compliance_calendar` | Compliance calendar for any UK business. One list of what is due when for any UK business, overdue first. |
| `company_filing_check` | Check a company's Companies House filing dates. Reads the Companies House register live for a UK company number or name: status, confirmation statement and accounts next due dates and whether either is overdue, insolvency history, strike off notices and red flags. |
| `list_business_types` | Business types the calendar covers. Lists every business type compliance_calendar covers, with the items each adds on top of the employer, company and premises duties (item ids for last_done), the yes or no flags that switch items on or off, and the free trade pack with quotes, rules and live... |
| `business_rules_check` | Check an employer or company duty. Plain words summary of one common UK business duty (employers liability, pension re-enrolment, right to work, first aid, health and safety policy, ICO fee, confirmation statement, accounts, fire risk assessment, van MOT), with the verdict, what to do, the l... |
| `business_checklist` | Business checklists. Step by step checklists for a UK business: taking on a first employee, and the yearly review. |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **business-compliance-calendar**: Builds one compliance calendar for any UK business with the Nero Work Business Calendar: picks the business type, adds the employer, company and premises duties that apply, reads Companies House filing dates live from the company number, puts overdue items first with the law behind each, and books due trade checks through a ready Nero Work post_job when the owner says yes.
- **company-filing-dates**: Checks a UK limited company's Companies House filing dates live with the Nero Work Business Calendar: confirmation statement and accounts next due, overdue flags, status and red flags, then adds them to the business's compliance calendar.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http nero-work-business-calendar https://nero-work-business-calendar.nerolabs.workers.dev/mcp`
- **Cline:** add `"nero-work-business-calendar": { "type": "streamableHttp", "url": "https://nero-work-business-calendar.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/nero-work-business-calendar-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "nero-work-business-calendar": { "type": "http", "url": "https://nero-work-business-calendar.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "I run a cleaning company with 4 staff and one van, company number 16521432. The van had its MOT on 20th November last year. What is due?"
- "When are my company's confirmation statement and accounts due? Company number 16521432."
- "Which business types does the calendar cover?"

## Good to know

- Built for any UK business. Every answer shows its working and sources and lists what to check. The owner stays responsible for meeting the law; this is not legal advice.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Company filing dates come from the Companies House public register and places from postcodes.io (Open Government Licence), asked live each time.
- Duties and intervals were read from gov.uk, HSE, The Pensions Regulator, the ICO and legislation.gov.uk, summarised in our own words with the source named in every answer. Not legal advice.
- Due trade checks carry a ready Nero Work post_job; nothing is posted unless your assistant sends it.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://nero-work-business-calendar.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
