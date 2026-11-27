# Parlacall MCP server for phone calls

**Parlacall is a remote MCP server that lets you start phone calls abroad from Claude or ChatGPT.**
Add it as a Claude connector or in ChatGPT developer mode, sign in with OAuth,
and ask your assistant to call a number. It opens the Parlacall call page with
the number filled in; you press Call.

Ask your assistant to call your bank in Milan or a landline in Berlin. It
checks the per-minute rate, prices the exact number, and opens the call page
in your browser. The assistant can't dial on its own.

- Website and setup guide: https://parlacall.com/mcp
- Endpoint: `https://parlacall.com/api/mcp` (remote, Streamable HTTP)
- Sign-in: OAuth to your Parlacall account. No API key to copy.

This repository holds documentation and listing files only. The server runs at
parlacall.com.

## Connect

### Claude

Settings → Connectors → Add custom connector. Paste
`https://parlacall.com/api/mcp`, then sign in to Parlacall when Claude asks.

### ChatGPT

Turn on developer mode (Settings → Apps → Advanced settings), create a
connector with the URL `https://parlacall.com/api/mcp`, then sign in to
Parlacall when ChatGPT asks.

### Clients that use an API key

Create a key in Parlacall: Settings → AI assistants. The key is shown once.
Store it in your MCP client config, never in code or logs.

```json
{
  "url": "https://parlacall.com/api/mcp",
  "transport": "streamable-http",
  "headers": {
    "Authorization": "Bearer pck_YOUR_KEY"
  }
}
```

## What you can ask

- "Call my bank in Milan: +39 02 1234 5678."
- "How much does it cost to call a German landline?"
- "What would ten minutes to that number cost, and does my balance cover it?"
- "Which of my calls this week failed?"

## Tools

| Tool | What it does |
|---|---|
| `get_call_rate` | Per-minute rate to a country, standard or with translation. Returns a link that opens the call page for that country, with the number filled in when you gave one. Prices are "from" prices: the cheaper of mobile and landline. |
| `quote_number` | Exact per-minute price for one number (mobile or landline), the minimum balance to start, about how many minutes your balance covers, and a call link. |
| `get_balance` | Credit balance of the connected account, or the team balance for a team connection. |
| `list_calls` | Your calls, newest first, with duration, cost and languages. Filters: date range, call mode, status, country. |
| `get_call` | One call by ID. Unknown IDs, or IDs from another account, return `not_found`. |
| `list_caller_ids` | Your numbers registered as caller ID, with status. |
| `prepare_caller_id_verification` | A link that opens Parlacall with a number ready to verify. The number travels in the link fragment, not the query string. |

Every tool is read-only. No tool places a call, moves money, sends or reads
verification codes, or changes your caller IDs. Calls start only when you
press Call in the browser.

## FAQ

**Can ChatGPT or Claude make phone calls with this server?**
They can set the call up, not place it. The assistant checks the rate and
opens Parlacall's call page with the country and number filled in. You press
Call in your browser, and the call runs on Parlacall at its per-minute rate.

**Do I need an API key?**
No. Claude and ChatGPT connect to the remote MCP server URL and sign you in
with OAuth. API keys exist only for clients that can't do OAuth.

**What does a call cost?**
The price per minute for the country and number type: see
[international call rates](https://parlacall.com/en/rates). `get_call_rate`
and `quote_number` show the price before you dial.

**Does the assistant see my calls?**
Only what the tools return, when you ask: your call history, balance and
caller IDs. Disconnect the connector in Parlacall Settings to stop access.

## Privacy

Connecting an AI assistant shares, at your direction, the data each tool
returns: dialed numbers, country, duration, cost, call mode, languages, end
reason, contact names, and for team connections the team member who placed
each call. Disconnect the assistant or revoke the key in Parlacall Settings at
any time.

Privacy policy: https://parlacall.com/en/privacy

## Listing files

- [`server.json`](server.json): official MCP Registry entry (`com.parlacall/parlacall`)
- [`glama.json`](glama.json): Glama maintainer claim

## Support

support@parlacall.com
