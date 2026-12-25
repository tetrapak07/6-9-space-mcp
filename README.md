# 6-9.space MCP server

Remote MCP server of [6-9.space](https://6-9.space/), a reference site about licensing data for AI. An assistant can search companies that buy or sell data, licensing deals, laws, court cases and news, investors in AI data companies, and vacancies in AI training and at AI labs.

- Endpoint: `https://api.6-9.space/mcp`
- Transport: Streamable HTTP
- Sign-in: not needed
- Instructions for each AI chat: https://6-9.space/mcp/
- Official MCP Registry name: `io.github.tetrapak07/6-9-space`

The server is hosted by 6-9.space, so there is nothing to install. This repository holds only the documentation and the registry manifest. The source code of the server is not public.

## Connect

Claude Code:

```bash
claude mcp add --transport http 6-9-space https://api.6-9.space/mcp
```

Clients with a JSON configuration (Cursor and others):

```json
{
  "mcpServers": {
    "6-9-space": {
      "url": "https://api.6-9.space/mcp"
    }
  }
}
```

In Claude, ChatGPT and other chats, add a custom connector with the endpoint above and no authentication.

## Example questions

- Which companies buy source code for AI training and accept sellers?
- What are the three latest AI data licensing deals?
- What does Article 53 of the EU AI Act require about training data?
- Find remote AI training jobs for Python developers.
- Which investors backed Mercor?

## Tools

| Tool | What it does |
| --- | --- |
| `search` | Searches the whole site |
| `fetch` | Returns the full text of a page |
| `browse_section` | Lists the pages of a section, newest first |
| `find_companies` | Searches data buyers, brokers, marketplaces, vendors and AI labs |
| `find_investors` | Searches investors in AI data companies |
| `search_jobs` | Searches vacancies in AI training and expert work |
| `search_lab_jobs` | Searches staff vacancies of AI labs |
| `request_introduction` | Sends a free request to be introduced to data buyers or sellers |
| `subscribe_job_alerts` | Subscribes a person to e-mails about similar vacancies |
| `get_services` | Returns the paid services and their prices |
| `get_free_slots` | Returns free times for a call |
| `order_service` | Orders a consultation, a course or a guide |
| `find_promotable_listings` | Finds a listing that can be promoted |
| `order_placement` | Orders a paid listing |
| `check_order` | Shows the state of an order |
| `cancel_order` | Cancels an unpaid order |
| `stop_placement_renewal` | Stops the renewal of a paid listing |

Tools that send or order something ask for the consent of the person first. Paid orders return a Stripe payment page that the person opens and pays on; no tool takes card details.

An edition without sponsored entries, orders and mailings (8 tools) is at `https://api.6-9.space/mcp/directory`.

## Good to know

- Some results of the main edition are sponsored. 6-9.space may earn a referral commission from platforms and partners it links to: https://6-9.space/disclosure/
- Privacy: https://6-9.space/privacy/
- Terms: https://6-9.space/terms/
- Questions and security reports: contact@6-9.space
