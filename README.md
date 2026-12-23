# Registru Companii MCP server

Ask Claude, ChatGPT, Cursor, Codex or any MCP client about **any Romanian
company**, and get answers from the official public registers: the Trade
Register (ONRC), ANAF tax status and annual financial statements, Monitorul
Oficial (Official Gazette of Romania), the insolvency bulletin (BPI), court
cases and public procurement (SEAP).

- **Server URL:** `https://api.registrucompanii.ro/public/mcp`
- **Transport:** Streamable HTTP, hosted. There is nothing to install.
- **Sign-in:** OAuth with your Registru Companii account, or an API key for
  clients that can't do OAuth.
- **Read-only:** the server never changes anything.
- **Docs:** https://registrucompanii.ro/ai/documentatie
- **Listed in:** Claude's connector directory, the official
  [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ro.registrucompanii)
  as `ro.registrucompanii/mcp`, and as a Claude plugin with research skills
  ([registrucompanii/claude-plugin](https://github.com/registrucompanii/claude-plugin)).

This repository only documents the hosted server; it has no code to run.

## What you can ask

Ask in your own words; the AI app picks the tools.

- "What's the CUI of Transilvania Logistic in Cluj, and where is it registered?"
- "How have its turnover, profit and headcount changed over the last five years?"
- "Is it safe to work with this company? Does it owe tax or face lawsuits?"
- "Which are the 10 largest construction companies in Brasov county by turnover?"
- "Which public contracts did it win last year, and who were the buyers?"
- "Which IT companies were registered in Cluj this week?"
- "Which open public tenders could my company bid for, and what do they require?"

## Connect

### Claude (claude.ai and the desktop app)

Registru Companii is in Claude's connector directory: open **Settings →
Connectors**, find Registru Companii, click **Connect**, sign in and click
**Allow**.

Or add it by hand: **Settings → Connectors → Add custom connector**, name it
`Registru Companii`, paste `https://api.registrucompanii.ro/public/mcp`, then
**Add**, **Connect**, sign in and **Allow**.

### ChatGPT

1. On chatgpt.com open **Plugins**, click **Add → Add custom MCP server**
   (available on paid ChatGPT plans).
2. Name it `Registru Companii`, paste the server URL, keep **OAuth**, tick the
   confirmation and click **Create as a plugin**.
3. Click **Connect**, sign in and click **Allow**. In a chat, pick Registru
   Companii from the **+** menu.

### Claude Code

The plugin adds the server plus five research skills (supplier check, due
diligence, new-company prospects, market overview, tender opportunities):

```bash
claude plugin marketplace add registrucompanii/claude-plugin
claude plugin install registru-companii@registru-companii
```

Or only the server:

```bash
claude mcp add --transport http registrucompanii https://api.registrucompanii.ro/public/mcp
```

Then type `/mcp` in Claude Code and choose `registrucompanii` to sign in.

### Codex

```bash
codex mcp add registrucompanii --url https://api.registrucompanii.ro/public/mcp
codex mcp login registrucompanii
```

### Cursor

```json
// ~/.cursor/mcp.json
{
  "mcpServers": {
    "registrucompanii": { "url": "https://api.registrucompanii.ro/public/mcp" }
  }
}
```

### VS Code

```json
// .vscode/mcp.json
{
  "servers": {
    "registrucompanii": { "type": "http", "url": "https://api.registrucompanii.ro/public/mcp" }
  }
}
```

### Any other MCP client, or with an API key

Add an HTTP (Streamable HTTP) server with the URL above. If the client can't
do OAuth, create a key at https://registrucompanii.ro/account/api and send it
as `Authorization: Bearer <key>`. Never put the key in the URL.

## Tools

| Tool | What it does |
|---|---|
| `resolve_company` | Find a company by name or CUI |
| `search_companies` | Search by name, county, CAEN code and figures |
| `get_company` | Company profile: identity, status, CAEN, VAT |
| `check_company` | "Can I work with this company?": status, VAT, insolvency, court cases, recent results |
| `compare_companies` | 2 to 5 companies side by side |
| `due_diligence_report` | A full file on one company in a single answer |
| `get_financials` | Annual financial statements over the years |
| `get_company_timeline` | Dated history: registry changes, tax status, insolvency, court cases |
| `get_procurement` | Public contracts won |
| `search_tenders` | Open public tenders by words, CPV code, county, value and deadline, or only the ones added since a date |
| `get_tender` | One tender in full: lots, requirements, documents, past winners |
| `find_tenders_for_company` | Open tenders that may fit a company, with the reasons |
| `list_upcoming_tenders` | What public buyers plan to buy next: yearly plans, consultations, yearly repeats |
| `get_company_people` | Shareholders and administrators |
| `get_company_contacts` | Contact details |
| `list_new_companies` | Newly registered companies by date, county and CAEN |
| `list_insolvencies` | Companies in insolvency |
| `list_tax_arrears` | Companies on the published tax arrears list |
| `rank_companies` | Top companies by turnover, profit, employees or debt |
| `compare_to_peers` | A company's rank among same-sector companies in its county |
| `sector_stats` | Sector and county figures |
| `monitored_changes` | Changes at the companies you monitor |
| `lookup_values` | CAEN codes and county names |
| `account_status` | Your plan and what is left |

Which tools you see depends on your plan; the server only lists the ones your
plan can use.

## Plans

A free account can look up to 20 public company profiles a day from an AI
app. Website plans (Silver, Gold, Platinum) and API data plans unlock more
data and higher limits; the connection uses the plan you already have. Every
answer ends with what it cost and what is left. Plans and prices:
https://registrucompanii.ro/pricing

## Data about people: sources, legal basis, opt-out

Some answers include personal data that appears in a business context: the
names of a company's shareholders and administrators, and the business contact
channels (phone, email, website) on file for an active company.

- **Sources:** the Trade Register (ONRC open data on data.gov.ro), ANAF (the
  phone a company declared at fiscal registration), the company's own website,
  and public business listings such as Google Places.
- **Legal basis:** legitimate interest, Article 6(1)(f) GDPR (checking
  suppliers and customers, due diligence, business prospecting), under a
  legitimate interest assessment with data minimisation. Contact details are
  shown only for active companies.
- **Opt out:** anyone listed can object or ask for removal at
  https://registrucompanii.ro/support/data-rights or by email to
  contact@registrucompanii.ro. Approved removals apply to the website and to
  this server alike.
- **Details:** https://registrucompanii.ro/legal/privacy

## Support

Email support@registrucompanii.ro with the `request_id` from the response.
Service status: `GET https://api.registrucompanii.ro/healthz`

Registru Companii is operated by TMTRG S.R.L., Romania.
