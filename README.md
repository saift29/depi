# B2B Generation — Dark Website

Open `index.html` locally or publish this folder with GitHub Pages. The six latest n8n workflow exports are included under `workflows/` and linked from the page.

## Included workflows
1. Lead Intake & Validation
2. Company Enrichment
3. Lead Qualification
4. Outreach Engine
5. Reply & Sales Management
6. Monitoring, Reporting & Scheduling

## Before importing / activating
- These are public-facing copies of the latest uploaded workflow exports. The original uploaded JSON files were not modified.
- Credential references have been removed. Reconnect your own Google Sheets, OpenAI, Gemini, Gmail, and Slack credentials after importing.
- Replace `YOUR_GOOGLE_SHEET_ID` with the spreadsheet ID for your CRM.
- Replace `YOUR_EMAIL@example.com` with the address that should receive operational notifications.
- Re-select the correct Slack channel where the workflow posts team alerts.
- Reconnect each Execute Workflow node to the corresponding newly imported workflow. The placeholder `YOUR_IMPORTED_WORKFLOW_ID` is intentional.
- Review Gmail, Google Sheets tabs, trigger settings, and environment-specific URLs before activating.
- The lead submission button still points to the existing n8n form URL from the website. Confirm that your n8n instance/domain remains reachable before publishing.

Do not activate the imported workflows until credentials, sheet references, workflow links, and trigger settings have been checked.
