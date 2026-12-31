# Brighton PartTimer — Remote MCP Server

Official Model Context Protocol (MCP) connector for **[Brighton PartTimer](https://www.brightonparttimer.co.uk)**, the independent local part-time job board for **Brighton & Hove** and **Shoreham-by-Sea, UK** (`BN1`, `BN2`, `BN3`, `BN41`, `BN42`, `BN43`).

- **Remote Endpoint (Streamable HTTP):** `https://www.brightonparttimer.co.uk/mcp`
- **Setup & Prompt Guide:** `https://www.brightonparttimer.co.uk/ai/`
- **Protocol Versions:** `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`
- **Authentication:** None required (100% public, strictly read-only, zero candidate PII)

---

## Supported AI Assistants

Connect in ~30 seconds from **ChatGPT**, **Meta Muse**, **Claude**, **Google Gemini**, or **Perplexity** — see full step-by-step instructions at [brightonparttimer.co.uk/ai/](https://www.brightonparttimer.co.uk/ai/).

### ChatGPT
1. Open **Plugins → Add → Add custom MCP server**.
2. Server URL: `https://www.brightonparttimer.co.uk/mcp` (Authentication: *No authentication*).

### Meta Muse
Send a single message in chat:
> *"Add this MCP server of Brighton PartTimer and then tell me how it can help my job hunt: https://www.brightonparttimer.co.uk/mcp"*

### Claude (`claude.ai`, Desktop & Mobile)
1. Open **Plugins → Add → Add custom connector**.
2. Server URL: `https://www.brightonparttimer.co.uk/mcp` (auto-detects *No sign-in*).

### Google Gemini
1. Open **More → Customize → Connectors → + Custom**.
2. MCP Server URL: `https://www.brightonparttimer.co.uk/mcp`, name it `Brighton PartTimer`, and invoke via `@Brighton PartTimer`.

### Perplexity
Switch **New session** to **Computer** and prompt it to connect `https://www.brightonparttimer.co.uk/mcp` (then invoke via `/brighton-parttimer`).

---

## Available Read-Only Tools (with Typed `inputSchema`, `outputSchema` & Annotations)

| Tool | Description | Annotations |
| :--- | :--- | :--- |
| `search_jobs` | Search live, daily-verified part-time vacancies by keyword, category hub (`retail`, `hospitality`, `student`, `hove`, `seasonal`, `weekend`, `churchill-square`), neighbourhood/postcode, minimum hourly pay (GBP), weekly hours, UK Student Visa compatibility (`<=20 hrs/wk`), official Brighton & Hove Bus routes (e.g. `25`), and National Rail station walk minutes. | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `get_job_details` | Retrieve full vacancy duties & requirements, verified local branch addresses, nearest National Rail station & bus stop walk times, historical employer pay benchmarks, live verification status, and direct application URL for a `job_id`. | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `search_employers` | Search 318+ tracked Brighton & Hove / Shoreham employers with historical hourly pay ranges, typical weekly hours, hiring cadence, fill speed, and verified local branches. | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `get_market_overview` | Get live active job counts across all 7 Job Hubs, top hiring neighbourhoods, geographic boundaries, and local hourly wage benchmarks. | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |

---

## Example Prompts

- *"Find me a Student Visa-friendly part-time job in Brighton (max 20 hours/week) along the 25 bus route paying at least £12.50/hr."*
- *"Here is my CV and availability — check Brighton PartTimer every hour and notify me the moment a matching shift goes live."*
- *"Show me weekend retail or café jobs in Hove within a 10-minute walk of Hove Station."*
- *"Which cafés, bakeries, or supermarkets in Brighton pay the highest typical hourly rate and hire students regularly?"*

---

## Publishing to the Official MCP Registry (`registry.modelcontextprotocol.io`)

Once the rollout gate in Brighton PartTimer Admin is switched to **Public Live**:

1. Create a lightweight public GitHub repository (`Pedipedro96/brighton-parttimer-mcp`) containing `server.json`, `README.md`, and `icon-512.png` from this folder (keeping the main Django application repository private).
2. Run `mcp-publisher` to verify domain ownership (`brightonparttimer.co.uk`) and publish `server.json`:
   ```bash
   mcp-publisher validate
   mcp-publisher publish
   ```

## Privacy & Compliance

Brighton PartTimer is registered with the UK Information Commissioner's Office (`C2097183`). This MCP server is **strictly read-only**: it never requests, processes, or stores candidate CVs, email addresses, or personal data, and candidates apply directly to employers via `https://www.brightonparttimer.co.uk`.
