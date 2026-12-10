# Form to CRM and Slack for n8n

An n8n workflow that serves a small contact form, creates or updates the person in HubSpot, and posts the submission to a Slack channel.

## What it does

1. **Form Trigger** serves the form and accepts a submission. The field labels become the incoming JSON keys.
2. **Normalise Submission** splits the name into first and last, lowercases the email, and keeps the message text.
3. **Upsert CRM Contact** creates the HubSpot contact, or updates it when the email already exists, so a repeated submission does not make a duplicate.
4. **Notify Slack** posts the name, email, company and message to the channel you pick.

## Requirements

- n8n 1.x, self-hosted or cloud
- A HubSpot account and a HubSpot credential in n8n
- A Slack workspace and a Slack credential in n8n

## Import

1. Download `form-to-crm-and-slack.json`.
2. In n8n, open **Workflows**, then **Import from File**, and pick the file.
3. Fill in the fields below.
4. Activate the workflow and open the Form Trigger node to copy the form URL.

## What you must fill in

| Node | Field | What to put there |
| --- | --- | --- |
| Upsert CRM Contact | Credential | Your HubSpot credential |
| Notify Slack | Credential | Your Slack credential |
| Notify Slack | Channel | The channel id, replacing `REPLACE_WITH_SLACK_CHANNEL_ID` |

Nothing runs end to end until those are set. There is no bundled credential and no sample data in this repository.

## Notes on the CRM record

The contact record gets first name, last name, email and company. HubSpot contacts have no free-text message field, so the submission text goes to Slack only. If you want it on the record, add a note or engagement step for your own HubSpot setup.

## What this workflow does not do

- It does not validate the email beyond the form's own email field, and it does not stop spam.
- It does not create a deal, a ticket or a task.
- It does not retry a failed HubSpot or Slack call. If either fails, the workflow stops at that node.
- It holds no customer data, credentials or vendor configuration.

## Where this comes from

This workflow is free to use. I build n8n workflows like this on Fiverr: [n8n automation workflows for IT and security teams](https://www.fiverr.com/cloudshift360/build-n8n-automation-workflows-for-your-it-and-security-team).
