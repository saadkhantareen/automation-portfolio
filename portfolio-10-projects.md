# Featured Portfolio - 5 Industries, 2 Projects Each

10 real projects only. Each project has its own folder with a problem, solution, workflow steps, setup guide, and a ready-to-import `workflow.json`. Open a project folder to see the full project, not just a JSON file.

Tools: n8n, Make, Zapier, GoHighLevel, AI Automation


## Project folders - open these, not just the JSON

1. Real Estate - Facebook Leads to CRM: [projects/01-real-estate-facebook-leads-to-crm/](projects/01-real-estate-facebook-leads-to-crm/)
2. Real Estate - AI Lead Qualification: [projects/02-real-estate-ai-lead-qualification/](projects/02-real-estate-ai-lead-qualification/)
3. E-commerce - Shopify to Odoo: [projects/03-ecommerce-shopify-customers-to-odoo/](projects/03-ecommerce-shopify-customers-to-odoo/)
4. E-commerce - WooCommerce to Slack: [projects/04-ecommerce-woocommerce-product-to-slack/](projects/04-ecommerce-woocommerce-product-to-slack/)
5. Healthcare - Calendly to Notion: [projects/05-healthcare-calendly-booking-to-notion/](projects/05-healthcare-calendly-booking-to-notion/)
6. Healthcare - Sheets to Calendar: [projects/06-healthcare-sheets-to-google-calendar/](projects/06-healthcare-sheets-to-google-calendar/)
7. Education - Typeform to Airtable: [projects/07-education-typeform-to-airtable/](projects/07-education-typeform-to-airtable/)
8. Education - Gmail AI Evaluation: [projects/08-education-gmail-ai-evaluation-to-sheets/](projects/08-education-gmail-ai-evaluation-to-sheets/)
9. Local Services - Lead to WhatsApp: [projects/09-local-services-lead-to-whatsapp/](projects/09-local-services-lead-to-whatsapp/)
10. Local Services - Stripe Paid to HubSpot + Slack: [projects/10-local-services-stripe-paid-to-hubspot-slack/](projects/10-local-services-stripe-paid-to-hubspot-slack/)

## 1. Real Estate

### 1.1 Facebook Lead Ads to CRM
- What it does: New Facebook lead is subscribed / added to the CRM automatically. No manual copy-paste.
- Flow: Facebook Lead Ads Trigger -> Subscribe lead in KlickTipp
- Nodes: 2 real nodes, easy
- File: [workflows/Facebookleadads/0896_Facebookleadads_Stickynote_Automate_Triggered.json](workflows/Facebookleadads/0896_Facebookleadads_Stickynote_Automate_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Facebookleadads/0896_Facebookleadads_Stickynote_Automate_Triggered.json

### 1.2 AI Lead Qualification in Google Sheets
- What it does: New lead in Google Sheets is qualified by GPT-4, status is updated in the sheet automatically.
- Flow: Google Sheets Trigger -> Qualify leads with GPT -> Update lead status in Google Sheets
- Nodes: 5 real nodes, easy
- File: [workflows/Openai/1177_Openai_GoogleSheets_Create_Triggered.json](workflows/Openai/1177_Openai_GoogleSheets_Create_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Openai/1177_Openai_GoogleSheets_Create_Triggered.json

## 2. E-commerce / Online Store

### 2.1 Shopify Customers to Odoo Contacts
- What it does: New Shopify customer is synced to Odoo as a contact automatically.
- Flow: Shopify Trigger -> Filter -> Search Odoo Contact -> Create Contact in Odoo
- Nodes: 5 real nodes, easy
- File: [workflows/Shopify/1786_Shopify_Filter_Create_Triggered.json](workflows/Shopify/1786_Shopify_Filter_Create_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Shopify/1786_Shopify_Filter_Create_Triggered.json

### 2.2 WooCommerce New Product to Slack
- What it does: When a new WooCommerce product is created, the team gets a Slack alert instantly.
- Flow: WooCommerce Trigger (Product Created) -> Send to Slack
- Nodes: 2 real nodes, easy
- File: [workflows/Woocommerce/1148_Woocommerce_Slack_Create_Triggered.json](workflows/Woocommerce/1148_Woocommerce_Slack_Create_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Woocommerce/1148_Woocommerce_Slack_Create_Triggered.json

## 3. Healthcare / Clinics

### 3.1 Calendly Booking to Notion
- What it does: New Calendly booking is logged in Notion automatically. No manual entry.
- Flow: Calendly Trigger -> Notion
- Nodes: 2 real nodes, easy
- File: [workflows/Calendly/0039_Calendly_Notion_Automate_Triggered.json](workflows/Calendly/0039_Calendly_Notion_Automate_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Calendly/0039_Calendly_Notion_Automate_Triggered.json

### 3.2 Google Sheets to Google Calendar Events
- What it does: New event entry in Google Sheets creates a Google Calendar event automatically.
- Flow: New Event Entry Listener -> Event Date Formatter -> Google Calendar Event Creator
- Nodes: 3 real nodes, easy
- File: [workflows/Googlecalendar/1346_GoogleCalendar_GoogleSheets_Automate_Triggered.json](workflows/Googlecalendar/1346_GoogleCalendar_GoogleSheets_Automate_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Googlecalendar/1346_GoogleCalendar_GoogleSheets_Automate_Triggered.json

## 4. Education / Coaching

### 4.1 Course Enquiry Form to Airtable
- What it does: Typeform course enquiry is saved to Airtable automatically.
- Flow: Typeform Trigger -> Airtable
- Nodes: 2 real nodes, easy
- File: [workflows/Typeform/1018_Typeform_Airtable_Automation_Triggered.json](workflows/Typeform/1018_Typeform_Airtable_Automation_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Typeform/1018_Typeform_Airtable_Automation_Triggered.json

### 4.2 Gmail Enquiry / Resume AI Evaluation to Sheets
- What it does: New email with a PDF is evaluated by AI (GPT-4o-mini) and the result is added to Google Sheets.
- Flow: Gmail Trigger -> Extract text from PDF -> AI Agent evaluates -> Add result to Google Sheets
- Nodes: 6 real nodes, easy
- File: [workflows/Gmail/0852_Gmail_GoogleSheets_Create_Triggered.json](workflows/Gmail/0852_Gmail_GoogleSheets_Create_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Gmail/0852_Gmail_GoogleSheets_Create_Triggered.json

## 5. Local Services / B2B Agencies - Sales Pipeline

### 5.1 New Lead to WhatsApp Instantly (Twilio)
- What it does: New Typeform lead is sent a WhatsApp message via Twilio instantly. Speed-to-lead.
- Flow: Typeform Trigger -> Twilio -> Set
- Nodes: 3 real nodes, easy
- File: [workflows/Twilio/0354_Twilio_Typeform_Send_Triggered.json](workflows/Twilio/0354_Twilio_Typeform_Send_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Twilio/0354_Twilio_Typeform_Send_Triggered.json

### 5.2 Stripe Invoice Paid to HubSpot + Slack
- What it does: When a Stripe invoice is paid, the HubSpot deal is updated to Paid and the team is notified in Slack.
- Flow: Stripe Invoice Paid -> Update HubSpot Deal -> Send Slack message
- Nodes: 8 real nodes, easy to follow
- File: [workflows/Slack/0008_Slack_Stripe_Create_Triggered.json](workflows/Slack/0008_Slack_Stripe_Create_Triggered.json)
- Link: https://github.com/saadkhantareen/automation-portfolio/blob/main/workflows/Slack/0008_Slack_Stripe_Create_Triggered.json

## How to use

1. Open the link, download the `.json` file
2. In n8n: Workflows > Import from File
3. Connect your own credentials (Gmail, Sheets, CRM, WhatsApp, OpenAI, etc.)
4. Test with sample data, then activate

Full library is still in `workflows/` if a client needs another workflow, but these 10 are the portfolio.
