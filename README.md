# Google Drive to Airtable sync

n8n workflow that detects new files in a Google Drive folder, shares them with an email address, then stores their metadata in an Airtable table.

![n8n workflow](workflow.png)

## Objective

Automate the tracking of files dropped into a Google Drive folder: each new file is shared with a fixed recipient and referenced in Airtable (file ID, creation date, recipient email).

## Prerequisites / Configuration

- Self-hosted n8n (tested with v2.13.3 via Docker)
- Google Drive API enabled in a Google Cloud project
- Google Drive OAuth2 credential configured in n8n
- Airtable Personal Access Token (scopes: `data.records:read`, `data.records:write`, `schema.bases:read`)
- Airtable table created with the following fields:

| Field | Type |
|---|---|
| ID fichier | Long text |
| Date de création | Date (time enabled) |
| Email destinataire | Email |

## Installation

1. Import the `workflow.json` file into n8n (**Workflows > Import**)
2. Set up the Google Drive and Airtable credentials in n8n
3. Select the Google Drive folder to watch in the **Search files and folders** node
4. Replace `destinataire@example.com` with the recipient email in the **Share file** and **Create a record** nodes
5. Publish the workflow

## Author

Olivia TOSSOU ([GitHub](https://github.com/olivia-create-dev))
