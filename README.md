![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?style=flat&logo=n8n&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-integrated-34A853?style=flat&logo=googlesheets&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-notifications-4A154B?style=flat&logo=slack&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-auto--reply-EA4335?style=flat&logo=gmail&logoColor=white)
![Status](https://img.shields.io/badge/status-active-brightgreen)


Data Silo Solution - n8n Workflow

An n8n workflow to solve the data silo problem that's common in companies: new lead/inquiry data scattered across many tools that has to be entered manually one by one.

What does this workflow do?

When a new lead comes in (e.g., from a website form), this workflow automatically:

Receives data via Webhook
Cleans/normalizes the data format (email, name, etc.)
Checks for duplicates in Google Sheets (as the central database)
Saves/updates the data in Google Sheets
Sends a notification to the sales team's Slack channel
Sends an auto-reply email to the lead via Gmail

One data entry point → automatically distributed to all the systems that need it, without staff having to copy-paste manually.

                               Requirements
n8n instance (self-hosted or n8n Cloud)
Google account (Google Sheets) with OAuth2 credential
Slack account with Bot Token / OAuth2 credential
Gmail account with OAuth2 credential
Installation Steps
Clone or download this repo
Open n8n → Workflows → Import from File
Select the file data-silo-solution-workflow.json
Create a new Google Sheet named Leads with the columns:
name | email | phone | message | source | date_received
In each node (Google Sheets, Slack, Gmail), attach your account credentials
Replace REPLACE_WITH_SPREADSHEET_ID with your spreadsheet ID
Adjust the Slack channel name (default: sales-leads)
Activate the workflow (toggle Active)
Connect the webhook URL to your website form (Typeform, WordPress, custom form, etc.)
Customization
Replace Google Sheets with a real CRM (HubSpot, Pipedrive, Salesforce) using an HTTP Request node or a dedicated CRM node
Add logic to assign leads to specific sales reps (round-robin)
Add validation/spam filtering before saving data

