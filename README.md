# Ascora API integration and MCP server: connect Ascora to ChatGPT, Claude and any AI agent

**Ascora API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Ascora account.** Ascora has an API key in Administration and a Zapier app, but no official MCP server and no ChatGPT or Claude app; Zapier MCP covers only its Zapier actions. Cotlet.dev connects your own signed-in Ascora account to any AI agent, so you ask in plain words and the AI follows up quotes, schedules jobs and chases invoices for you.

## What you can ask

> List unscheduled Ascora jobs and suggest a tech and slot for each tomorrow.

> Which Ascora quotes are older than 7 days with no answer? Draft a follow-up for each.

> Check this week's timesheets and flag missing or overlapping hours.

> Match this week's supplier invoices to jobs and list the ones with no job.

> Find completed jobs that have no invoice yet.

## What tradies ask their AI to do in Ascora

From tradies' posts on Reddit, Facebook groups, review sites and the Ascora help center (checked 25 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Fill tomorrow's scheduler | "List unscheduled jobs and suggest a tech and time slot for each tomorrow. Book after my OK." | Daily |
| Follow up quotes | "Which quotes are older than 7 days with no answer? Draft a follow-up for each." | Weekly |
| Sort new enquiries | "Turn today's new enquiries into quotes or jobs and tell me which need a site visit." | Daily |
| Timesheets before payroll | "Check this week's timesheets and flag missing or overlapping hours before payroll." | Weekly |
| Supplier invoices | "Match this week's supplier invoices to jobs and list the ones with no job." | Weekly |
| Jobs missing invoices | "Find completed jobs with no invoice and list them with the customer." | Weekly |

Your AI asks you before it sends, buys, replies or changes anything. Payments stay in your hands.

## Ascora API

Ascora has its own API: an admin generates a key in Administration > API Settings, described in the [Ascora API settings guide](https://www.ascora.com.au/kb/api-settings).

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Ascora tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"ascora":{"command":"uvx","args":["ascora-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t ascora-mcp .
docker run -i --rm -e COTLET_API_KEY ascora-mcp
```

Tools: `ascora_guide`, `ascora_status`, `ascora_open`, `ascora_read`, `ascora_click`, `ascora_type`, `ascora_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install ascora-mcp        # or run it once: uvx ascora-mcp connect
ascora-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 ascora_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 ascora_agent.py status    # is Ascora ready in your Cotlet.dev account
python3 ascora_agent.py guide     # Ascora screens and sign-in link
python3 ascora_agent.py read      # open Ascora, read the page, close the browser
python3 ascora_agent.py tools     # list Cotlet.dev tools
python3 ascora_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Ascora

These are real jobs Ascora users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Ascora account.

### Scheduler and enquiries

#### Can ChatGPT or Claude fill tomorrow's scheduler in Ascora for me?

Yes. With Cotlet, your agent opens the Ascora scheduler, lists the unscheduled jobs and suggests a technician and time slot for each gap tomorrow. Nothing is booked until you say yes.

Ask your agent: "List my unscheduled Ascora jobs and suggest a technician and time slot for each one tomorrow. Book only after my OK."

As an API endpoint: Yes. Save the gap check as an endpoint in Cotlet and call it at 3 pm each day from n8n, Make or Zapier to get the list of jobs still unscheduled.

#### Can ChatGPT or Claude sort my new enquiries in Ascora and turn them into quotes or jobs?

Yes. Ascora runs enquiry, quote and job as one flow. With Cotlet, your agent reads today's new enquiries, says which need a site visit and prepares a quote or job for the rest. Nothing is created until you say yes.

Ask your agent: "Read today's new Ascora enquiries, turn the simple ones into draft quotes or jobs and tell me which need a site visit."

As an API endpoint: Yes. Save the enquiry check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the new enquiries sorted by job type.

### Quotes and invoices

#### Can ChatGPT or Claude follow up my unanswered quotes in Ascora?

Yes. With Cotlet, your agent lists the Ascora quotes older than 7 days with no answer and drafts a short follow-up for each customer. Nothing is sent until you say yes.

Ask your agent: "List Ascora quotes older than 7 days with no answer and draft a short follow-up for each customer."

As an API endpoint: Yes. Save the open-quote list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to see which quotes need a nudge.

#### Can ChatGPT or Claude find completed jobs in Ascora that have no invoice yet?

Yes. With Cotlet, your agent goes through the completed jobs in your signed-in Ascora account and lists the ones with no invoice, with the customer and job total. Creating the missing invoices waits until you say yes.

Ask your agent: "Find completed Ascora jobs from this month with no invoice and list each with the customer and total."

As an API endpoint: Yes. Save the missing-invoice list as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to get it by email.

#### Can AI match supplier invoices to Ascora jobs?

Yes. Ascora imports invoices from supported suppliers, by manual or automatic import. With Cotlet, your agent reads the other supplier invoices (from your signed-in email or supplier portals), matches them to Ascora jobs by job number and gives you a table with the ones it could not place. It only reads.

Ask your agent: "Match this week's supplier invoices to Ascora jobs by job number and list the invoices that have no job."

As an API endpoint: Yes. Save the matching step as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to get the unmatched invoices.

### Timesheets and payroll

#### Can AI check Ascora timesheets before payroll?

Yes. With Cotlet, your agent reads the week's timesheets in your signed-in Ascora account and flags missing or overlapping hours for each staff member. Nothing changes until you say yes.

Ask your agent: "Check this week's Ascora timesheets and flag missing or overlapping hours for each staff member before I run payroll."

As an API endpoint: Yes. Save the timesheet check as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier before payroll.

## Questions from Ascora users

**Does Ascora have an API?**

Yes. An Ascora admin generates a key in Administration > API Settings to push and pull data (checked 25 Nov 2026). Building on it means writing code. Cotlet.dev works in your own Ascora account, so your AI agent can read the scheduler, quotes and invoices with no key.

**Is there an official Ascora MCP server?**

No official one. Ascora publishes no MCP server and no ChatGPT or Claude app (checked 25 Nov 2026). Zapier MCP turns its Zapier actions into tools. Cotlet.dev is a hosted MCP server that works in your signed-in Ascora account with Claude, ChatGPT, Cursor, Codex and n8n.

**How do I connect Ascora to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Ascora once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Ascora API key.

**Can Claude schedule jobs in Ascora?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude shows each booking and waits for your OK before it schedules.

**Can AI check Ascora timesheets before payroll?**

Yes. Your AI reads the week's timesheets, flags missing or overlapping hours and lists them per staff member. It changes nothing without your OK.

**Can AI match supplier invoices to Ascora jobs?**

It reads supplier invoices in your account, matches them to jobs by job number and lists the ones it could not place.

## Find it on

- [Ascora on Cotlet.dev](https://cotlet.dev/integrations/mcp/ascora?utm_source=github&utm_medium=readme&utm_campaign=ascora&utm_content=find)
- [PyPI package ascora-mcp](https://pypi.org/project/ascora-mcp/)
- [Odel](https://odel.app/modules/cotlet/ascora)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/ascora/)
- [Step-by-step guide (PDF) on Internet Archive](https://archive.org/details/cotlet-connect-ascora-to-ai-agents-guide)

## Also works with

- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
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
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/ascora?utm_source=github&utm_medium=readme&utm_campaign=ascora

Start free: https://cotlet.dev/signup?app=ascora&utm_source=github&utm_medium=readme&utm_campaign=ascora
