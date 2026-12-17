# Property Lead Engine

> **Status: tested with stand ins only. Do not use with real customers yet.**

A free n8n workflow for home builders and other businesses where enquiries sit in a shared inbox and replies are slow.

The demo business is Harrow Vale Homes, an invented new home builder in Leicestershire.

## How it works

```mermaid
flowchart TD
  A[Enquiry from website, portal, ad or phone] --> B[Tidy and check details]
  B --> C[Save it and remove duplicates]
  C --> D[Give it an owner]
  D --> E[Alert sales by email]
  C --> F[AI summary and a safe draft reply]
  F --> G[A person checks and sends]
  D --> H[Chase overdue leads and report weekly]
```

![The enquiry journey before and after](docs/diagram-before-after.png)

## What you need

| Tool | Why |
|---|---|
| n8n (tested on 2.50.11) | Runs the workflow |
| Airtable | Holds contacts, enquiries and the sales team. The free plan is too small for real volume |
| Google Gemini API key | Writes a short summary |
| SMTP mail account | Sends alerts and reports |

## Set it up

Follow the [setup guide](docs/setup-guide.md). It takes about an hour. Never paste a key into the workflow file.

## What has been tested

| Check | How | Result |
|---|---|---|
| 70 workflow, 9 date and time and 3 browser checks | n8n 2.50.11 with stand ins for Airtable, Gemini and email, 14 December 2026 | 82 of 82 passed |
| Field names and value types | Written to a real Airtable base | Accepted |
| Whole workflow with real Airtable, Gemini and email accounts | Not yet run | Not tested |

Two new leads with the same details arriving at the same instant can be saved twice. Set `N8N_CONCURRENCY_PRODUCTION_LIMIT=1` on self hosted n8n to stop this.

## About

Designed by Prathamesh Kamat Satoskar, built and tested with AI tools. All sample data is invented. MIT licence, no warranty.
