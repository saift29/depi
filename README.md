# Nexora Automation — B2B Lead Management

DEPI graduation project | v1.0.1

[Project website](https://saift29.github.io/depi/)

## Architecture

| Module | Purpose |
|---|---|
| M01 | Intake, validation, duplicate and suppression checks |
| M02 | Website enrichment |
| M03 | Weighted qualification and hot/warm/cold routing |
| M04 | Personalized outreach, AI review, follow-ups and human review alerts |
| M05 | Reply classification, sales handoff, opt-outs and RAG answers |
| M06 | Error logging, Slack alerts, weekly reporting and scheduling |
| Knowledge Base | PDF ingestion into the n8n Simple Vector Store |

Hot leads go to sales; warm leads enter outreach; cold leads receive no outreach. Pricing and unsupported questions require human review.

## Setup

These public JSON files are sanitized templates, not live server backups. Import into n8n, configure credentials, replace resource ID placeholders, select CRM tabs (Leads, Messages, Deals, Suppression, Settings, Errors), reconnect sub-workflows and assign M06 as the error workflow for M01–M05. Configure Slack sales, human-review and system-alerts destinations and replace the report recipient. Upload your knowledge PDF to Drive, configure the file ID and run ingestion. Use matching embeddings and memory key in ingestion and retrieval. The Simple Vector Store is in-memory and must be repopulated after data loss or restart.

Before activation, test all routes with controlled test addresses, verify suppression and send limits, verify Slack delivery and RAG answers, and secure the intake endpoint and outbound website fetching. The project website links to the public production form at the project owner's request. Submit only authorized test leads. Public intake is not access-controlled; restrict access and secure outbound website fetching before general production use.

GitHub Pages hosts the project presentation, not the n8n backend. Live deployment and end-to-end verification are separate steps.
