# Automation Portfolio - Ready to Implement

**Featured portfolio: 5 industries, 2 projects each - 10 projects only. See [portfolio-10-projects.md](portfolio-10-projects.md) for the quoted list with direct links.**

Tools: n8n, Make, Zapier, GoHighLevel, AI Automation

Tools: n8n, Make, Zapier, GoHighLevel, AI Automation (OpenAI, Claude, Gemini)

This is a ready-to-deploy automation library. I import the matching workflow, connect the client's own accounts, customize the fields, prompts and routing for that business, test it, then activate it.

No industry-specific limit. General business automation is covered, including sales pipeline automation.

## What I can automate

1. **Sales Pipeline Automation** - lead capture to CRM to follow-up to closing
2. **Lead Generation and Enrichment** - scraping, validation, Sheets / CRM sync
3. **AI Lead Qualification and Scoring** - AI agent qualifies, scores and routes leads
4. **Email, SMS and WhatsApp Follow-up** - automatic follow-up if no reply
5. **Appointment Booking and Reminders** - Calendly / Cal.com + Calendar + SMS
6. **AI Chatbot and AI Sales Agent** - WhatsApp, Instagram DM, website inbox
7. **CRM Sync** - Stripe, Xero, QuickBooks, Google Sheets to GoHighLevel
8. **Review Collection** - after payment, automatic review request
9. **Content and Social Automation** - AI content, scheduling, cross-posting
10. **Data Sync and Reporting** - Slack, Notion, Sheets, email alerts

## Workflows in this repo

**2,061 ready-to-import n8n workflows in `workflows/`, in 188 folders by integration.**

Each file is a `.json` workflow. Import it in n8n: Workflows > Import from File, then connect your own credentials.

Browse online in the original library: https://zie619.github.io/n8n-workflows

### Start here by use case

| Use case | Folders in `workflows/` |
|---|---|
| Sales pipeline / CRM | `Hubspot`, `Pipedrive`, `Zohocrm`, `Keap`, `Copper`, `Odoo`, `Mondaycom` |
| Lead generation | `Hunter`, `Lemlist`, `Linkedin`, `Facebookleadads`, `Typeform`, `Jotform`, `Googlecontacts` |
| AI automation | `Openai`, `Summarize`, `Code`, `Http` |
| Email / SMS / WhatsApp | `Gmail`, `Mailchimp`, `Mailerlite`, `Convertkit`, `Twilio`, `Whatsapp`, `Telegram`, `Slack` |
| Appointments / calendar | `Calendly`, `Googlecalendar`, `Acuityscheduling` |
| Data / sheets / docs | `Googlesheets`, `Notion`, `Airtable`, `Googledrive`, `Microsoftoutlook`, `Microsoftonedrive` |
| Payments / invoices | `Stripe` (see also Make/Zapier folder), `Quickbooks`, `Paypal`, `Invoiceninja` |
| Forms / webhooks | `Webhook`, `Form`, `Typeform`, `Jotform`, `Rssfeedread`, `Schedule` |

Full folder list: see `workflows/`.

### Make, Zapier and GoHighLevel

See `make-zapier-ghl/README.md` for the open-source blueprints I use there:
GHL + Twilio speed-to-lead, QuickBooks paid invoice to WhatsApp review request, Facebook Lead Forms to Slack + nurture, Calendly to Zoom + HubSpot.

## How I implement a workflow for a client

1. Pick the matching workflow from this library
2. Import the `.json` into n8n
3. Connect the client's own credentials (Gmail, Sheets, CRM, WhatsApp, OpenAI, etc.)
4. Replace sheet IDs, channel names, email addresses and prompts with the client's own
5. Test with sample data, check every node output
6. Activate only after a clean test run

Imported workflows never carry working logins. Every node with a warning needs the client's own credential.

## Other libraries I use

- ScraperNode / awesome-n8n-templates - 8,697 templates, 25 categories, 236 integrations: https://github.com/ScraperNode/awesome-n8n-templates
- ritik-prog / n8n-automation-templates-5000 - 5,000+ sales, CRM, marketing and AI workflows: https://github.com/ritik-prog/n8n-automation-templates-5000
- Official n8n library - 13,000+ templates: https://n8n.io/workflows
- Make / Zapier / GoHighLevel blueprints: https://203mg.com/tools/open-source-automation-blueprint-library/

## Sources and license

This repo reuses open-source MIT-licensed workflow collections. See `SOURCES.md` for full attribution, original authors, licenses and links.

Workflows are starting points, not finished client systems. The client work is the customization, credential setup, testing and maintenance.

## Contact

Saad Abdullah - Automation, n8n / Make / Zapier / GoHighLevel / AI Agents
