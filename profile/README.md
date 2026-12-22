<p align="center">
  <a href="https://zooza.dev"><img src="https://zooza.dev/assets/og.png" alt="zooza.dev — The hard part is done." width="820"></a>
</p>

<h3 align="center">Build your own booking app. The back office is already running.</h3>

<p align="center">
  <a href="https://zooza.dev"><b>zooza.dev</b></a> ·
  <a href="https://docs.zooza.online">Developer docs</a> ·
  <a href="https://docs.zooza.online/api/">API reference</a> ·
  <a href="https://docs.zooza.online/starter-apps">Starter apps</a> ·
  <a href="https://help.zooza.online">Help center</a> ·
  <a href="https://signup.zooza.online">Sign up free</a>
</p>

---

**Zooza** runs bookings, terms, payments, make-up sessions, attendance and invoicing for businesses that teach
classes and courses: swim, dance, music, sports and language schools, kids' clubs, camps, multi-venue networks
and franchises.

This organisation holds **open-source starter apps** built on the Zooza API. Fork one, point your coding agent
at it, and ship your own app under your own brand. The rules every school needs are already handled by Zooza,
so your code only covers what makes you different.

## Starter apps

| App | What it does | Stack |
|---|---|---|
| [**attendance-dashboard**](https://github.com/zooza-platform/attendance-dashboard) | A read-only attendance report for clients, partners and anyone outside your team, without a Zooza login. Two views, filters, Excel export. In production at a Zooza customer. | Cloudflare Workers + Access, no database · MIT |

More are on the way. See [docs.zooza.online/starter-apps](https://docs.zooza.online/starter-apps).

## What you don't have to build

- **Business models:** terms, passes, memberships, pay-as-you-go, instalments, pro-rata pricing, sibling discounts, one parent account for all their children.
- **The awkward parts:** make-up sessions with rules, waiting lists, trials that turn into bookings.
- **Payments:** Stripe, GoCardless direct debit and local gateways. On your own gateway Zooza takes no cut.
- **Invoicing and messaging:** accounting integrations, email, SMS and WhatsApp.
- **Data:** GDPR consents, an audit log, and data hosted in the EU, UK or Asia.

## Start in five minutes

1. Create a free account at [signup.zooza.online](https://signup.zooza.online).
2. In the Zooza app, open **Developers → API keys** and create a key.
3. Exchange it for a token (`POST /v3/token`) and make your first call:
   [Getting started](https://docs.zooza.online/api/getting-started/).

## Building with an AI agent?

Give your agent the context first, so it writes your part and not ours:

```text
Build a booking page for my swim school on the Zooza API.
Read https://zooza.dev/llms.txt and https://docs.zooza.online/agent-setup.md first.
```

| For agents | |
|---|---|
| `llms.txt` | [zooza.dev/llms.txt](https://zooza.dev/llms.txt) · [docs.zooza.online/llms.txt](https://docs.zooza.online/llms.txt) |
| OpenAPI 3.0 | [api.zooza.app/v3/openapi.json](https://api.zooza.app/v3/openapi.json) (EU; UK and Asia in the docs) |
| Agent setup | [docs.zooza.online/agent-setup.md](https://docs.zooza.online/agent-setup.md) |
| MCP server | `https://mcp.zooza.app/mcp`: run classes, bookings and attendance from Claude and other MCP clients. [Open source](https://github.com/zooza-dev/zooza-mcp-server) · [Docs](https://docs.zooza.online/ai-assistants/) · [zooza.online/mcp](https://www.zooza.online/mcp/) |

---

<p align="center"><sub>Own your front end. Rent your back office. · <a href="https://zooza.dev">zooza.dev</a> · <a href="https://zooza.online">zooza.online</a></sub></p>
