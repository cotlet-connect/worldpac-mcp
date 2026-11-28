# Worldpac speedDIAL API integration and MCP server: connect Worldpac speedDIAL to ChatGPT, Claude and any AI agent

**Worldpac speedDIAL API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Worldpac speedDIAL account.** Worldpac has no official MCP server and no ChatGPT or Claude app; its speedDIAL API is a vendor integration for shop management software (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Worldpac speedDIAL account to any AI agent, so you ask in plain words and the AI helps you chase late and short-shipped orders, returns without credit and invoices matched to repair orders.

## What you can ask

> Which Worldpac orders are late, short shipped or marked received but not on my shelf? List them with the order number and ETA.

> List parts I returned to Worldpac that still have no credit, with the return date and the amount.

> Match this month's Worldpac invoices to my repair orders and list the ones where one order came on several invoices.

> Here are the parts on tomorrow's jobs. Show the Worldpac price and ETA next to my other suppliers and mark the cheapest in stock.

> Take the part numbers on this sheet and find the matching Worldpac part number, price and stock for each.

## What independent repair shop owners, service advisors and parts buyers ask their AI to do in Worldpac speedDIAL

From independent repair shop owners, service advisors and parts buyers' posts on Reddit, forums, review sites and the Worldpac speedDIAL help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Late and short-shipped orders | "Which Worldpac orders are late, short shipped or marked received but not on my shelf? List them with the order number and ETA." | Daily |
| Returns waiting for credit | "List parts I returned to Worldpac that still have no credit, with the return date and the amount." | Weekly |
| Invoices to repair orders | "Match this month's Worldpac invoices to my repair orders and list the ones where one order came on several invoices." | Monthly |
| Price check against other suppliers | "Here are the parts on tomorrow's jobs. Show the Worldpac price and ETA next to my other suppliers and mark the cheapest in stock." | When you ask |
| Match part numbers from a list | "Take the part numbers on this sheet and find the matching Worldpac part number, price and stock for each." | When you ask |
| Restock shelf parts | "Put the filters, pads and belts I use every week into a Worldpac cart. Show it to me before I order." | When you ask |
| Staff accounts and passwords | "List everyone who has a speedDIAL login at my shop and who has not used it in 90 days. Remove nobody yet." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Worldpac speedDIAL API

Worldpac has no self-serve API for a shop; the speedDIAL 2.0 SMS API is for shop management software vendors, and a shop gets its account number and token only to connect an approved system (checked 26 Nov 2026). With Cotlet.dev you build your own Worldpac speedDIAL API: show your AI agent a job once in your signed-in Worldpac speedDIAL account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/worldpac

Endpoints you can build in a few minutes (none of them exists until you build it):

- `late-orders`: Open orders that are late or short shipped
- `returns-without-credit`: Returns with no credit yet
- `invoices-by-month`: Invoices for a month with the repair order each belongs to
- `price-check`: Worldpac price, stock and ETA for a list of parts
- `part-number-match`: Worldpac part number, price and stock for each number on a list
- `shelf-cart`: Fill a cart with the parts you restock every week, after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/late-orders`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Worldpac speedDIAL tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"worldpac":{"command":"uvx","args":["worldpac-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t worldpac-mcp .
docker run -i --rm -e COTLET_API_KEY worldpac-mcp
```

Tools: `worldpac_guide`, `worldpac_status`, `worldpac_open`, `worldpac_read`, `worldpac_click`, `worldpac_type`, `worldpac_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install worldpac-mcp        # or run it once: uvx worldpac-mcp connect
worldpac-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 worldpac_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 worldpac_agent.py status    # is Worldpac speedDIAL ready in your Cotlet.dev account
python3 worldpac_agent.py guide     # Worldpac speedDIAL screens and sign-in link
python3 worldpac_agent.py read      # open Worldpac speedDIAL, read the page, close the browser
python3 worldpac_agent.py tools     # list Cotlet.dev tools
python3 worldpac_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Worldpac speedDIAL

These are real jobs Worldpac speedDIAL users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Worldpac speedDIAL account.

### Orders and returns

#### Can ChatGPT or Claude find late and short-shipped orders in Worldpac speedDIAL for me?

Yes. speedDIAL 2.0 shows orders, short ship alerts and proof of delivery. With Cotlet, your agent reads them in your signed-in account and lists orders that are late, short shipped or marked received but not on your shelf, with order number and ETA.

Ask your agent: "Which Worldpac orders are late, short shipped or marked received but not on my shelf? List them with the order number and ETA."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint, then call it every morning from n8n, Make or Zapier to get late orders in Slack.

#### Can ChatGPT or Claude list parts I returned to Worldpac speedDIAL that still have no credit?

Yes. speedDIAL 2.0 lets you start and track returns. With Cotlet, your agent reads the Returns screen in your signed-in account and lists parts that have no credit yet, with the return date and the amount.

Ask your agent: "List parts I returned to Worldpac that still have no credit, with the return date and the amount."

As an API endpoint: Yes. Save the returns check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Invoices and repair orders

#### Can ChatGPT or Claude match my Worldpac speedDIAL invoices to repair orders?

Partly. speedDIAL 2.0 has an Invoices screen with an Export Invoice list. With Cotlet, your agent reads this month's invoices, matches them to the repair orders in your shop software signed in in the same Cloud Browser and lists orders that came on several invoices.

Ask your agent: "Match this month's Worldpac invoices to my repair orders and list the ones where one order came on several invoices."

As an API endpoint: Yes. Save the monthly match as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

### Parts, prices and stock

#### Can ChatGPT or Claude compare Worldpac speedDIAL prices and ETAs with my other suppliers?

Yes. With Cotlet, your agent looks up each part on tomorrow's jobs in your signed-in speedDIAL account and in your other suppliers' sites signed in in the same Cloud Browser. It shows price and ETA side by side and marks the cheapest in stock.

Ask your agent: "Here are the parts on tomorrow's jobs. Show the Worldpac price and ETA next to my other suppliers and mark the cheapest in stock."

As an API endpoint: Yes. Save the price check as an endpoint in Cotlet that takes a list of parts, and call it from n8n, Make or a script.

#### Can ChatGPT or Claude match the part numbers on my list to Worldpac speedDIAL parts?

Yes. speedDIAL 2.0 searches by part number. With Cotlet, your agent searches each number from your sheet in your signed-in account and gives you the matching Worldpac part number, price and stock for each.

Ask your agent: "Take the part numbers on this sheet and find the matching Worldpac part number, price and stock for each."

As an API endpoint: Yes. Save the lookup as an endpoint in Cotlet that takes a list of numbers, and call it from n8n, Make or a script.

#### Can ChatGPT or Claude fill a Worldpac speedDIAL cart with the shelf parts I restock every week?

Yes. With Cotlet, your agent adds the filters, pads and belts you use every week to a cart in your signed-in speedDIAL account and shows you the cart. Nothing is ordered until you say yes, and Cotlet does not pay.

Ask your agent: "Put the filters, pads and belts I use every week into a Worldpac cart. Show it to me before I order."

### Staff logins

#### Can ChatGPT or Claude list who has a Worldpac speedDIAL login at my shop and who has not used it?

Partly. speedDIAL 2.0 has self-service user management. With Cotlet, your agent lists everyone with a login at your shop and who has not used it in 90 days. Removing logins and passwords stay with you, and Cotlet does not store passwords.

Ask your agent: "List everyone who has a speedDIAL login at my shop and who has not used it in 90 days. Remove nobody yet."

## Questions from Worldpac speedDIAL users

**Does Worldpac speedDIAL have an API?**

Worldpac has no self-serve API for a shop; the speedDIAL 2.0 SMS API is for shop management software vendors, and a shop gets its account number and token only to connect an approved system (checked 26 Nov 2026). With Cotlet.dev you build your own Worldpac speedDIAL API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/worldpac

**How do I connect Worldpac speedDIAL to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Worldpac speedDIAL once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Worldpac speedDIAL API key.

**Is there a way to use Claude with Worldpac speedDIAL?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Worldpac speedDIAL account.

**Is there a Worldpac speedDIAL MCP server?**

Worldpac speedDIAL has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Worldpac speedDIAL account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can AI check my Worldpac orders and returns for me?**

Yes. It works in your speedDIAL 2.0 account on the Orders and Returns screens, lists what is late or has no credit, and drafts a note to your rep after your OK.

**Do I need a Worldpac API token to use AI with speedDIAL?**

No. AI works in your speedDIAL account in the browser on the same screens you use. The API token is only for shop management systems approved by Worldpac.

## Find it on

- [Worldpac speedDIAL on Cotlet.dev](https://cotlet.dev/integrations/mcp/worldpac?utm_source=github&utm_medium=readme&utm_campaign=worldpac&utm_content=find)
- [PyPI package worldpac-mcp](https://pypi.org/project/worldpac-mcp/)
- [Odel](https://odel.app/modules/cotlet/worldpac)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/worldpac/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/worldpac?utm_source=github&utm_medium=readme&utm_campaign=worldpac

Start free: https://cotlet.dev/signup?app=worldpac&utm_source=github&utm_medium=readme&utm_campaign=worldpac
