# Sources and Attribution

This repo is a curated reuse of open-source MIT-licensed workflow collections. I did not write all 2,061 workflows from scratch. I deploy, customize and maintain them for clients.

## Main source in this repo

**Zie619 / n8n-workflows**
- Original repo: https://github.com/Zie619/n8n-workflows
- License: MIT, Copyright (c) 2025 Zie619 - see `LICENSE`
- Browse online: https://zie619.github.io/n8n-workflows
- Original README claims 4,343 workflows and 365 integrations. The clone used here on 2026-12-08 contained 2,061 `.json` workflow files in 188 folders under `workflows/`, totalling about 35 MB. That verified count is what is in this repo, not the 4,343 claim.
- Files in `workflows/` are copied unchanged from that repo, preserving folder and file names.

MIT license terms: you may use, copy, modify, merge, publish, distribute, sublicense and sell copies, provided the copyright notice and permission notice are included in all copies or substantial portions.

## Other libraries linked in the README (not copied here)

**ScraperNode / awesome-n8n-templates**
- https://github.com/ScraperNode/awesome-n8n-templates
- 8,697 templates, 25 categories, 236 integrations, 11 use cases, MIT licensed

**ritik-prog / n8n-automation-templates-5000**
- https://github.com/ritik-prog/n8n-automation-templates-5000
- 5,000+ production-grade n8n workflow templates, MIT licensed
- Browser: https://n8n-templates.ritiktechs.com

**Official n8n template library**
- https://n8n.io/workflows
- 13,000+ templates

**Make / Zapier / GoHighLevel blueprints - 203MG**
- https://203mg.com/tools/open-source-automation-blueprint-library/
- Open-source Zapier and Make.com JSON blueprints for GoHighLevel, Twilio, QuickBooks, Slack, HubSpot and others

## What I add for a client

- Selecting the right workflow for the client's process
- Connecting the client's own accounts and credentials
- Customizing fields, prompts, routing, tags and messages
- Testing with sample data and fixing errors
- Activation, monitoring and changes when the client's process changes

No workflow in this repo contains a working client credential. Placeholders such as YOUR_PASSWORD_HERE / YOUR_TOKEN_HERE must be replaced with the client's own credentials.
