# 📋 Project Form → Google Sheets + Slack + Gmail Automation

An n8n workflow that automates project intake by collecting client details via a form, storing them in Google Sheets, notifying the team on Slack, and sending a confirmation email to the client — all in one flow.

---

## 🚀 Workflow Overview

```
[Form Submission]
       │
       ├──► [Append to Google Sheets]
       │              │
       │              └──► [Send Gmail to Client]
       │
       └──► [Send Slack Notification]
```

---

## ✨ Features

- **Web Form** — Collects client name, email, project name, start date, and project description
- **Google Sheets** — Automatically appends each submission as a new row
- **Slack Notification** — Sends a formatted message to a team channel on every new submission
- **Gmail** — Sends a confirmation/project details email directly to the client

---

## 🧩 Nodes Used

| Node | Purpose |
|------|---------|
| `Form Trigger` | Displays a web form and captures submission data |
| `Google Sheets` | Appends the submitted data to a spreadsheet |
| `Slack` | Posts a summary message to a Slack channel |
| `Gmail` | Sends an email to the client with project details |

---

## 📝 Form Fields

| Field | Type | Required |
|-------|------|----------|
| Client Name | Text | ✅ Yes |
| Email | Email | ✅ Yes |
| Project Name | Text | ✅ Yes |
| Start Date | Date | ✅ Yes |
| Project Description | Text | ✅ Yes |

---

## ⚙️ Setup Instructions

### 1. Import the Workflow
- Open your n8n instance
- Go to **Workflows → Import**
- Upload the `mail_send.json` file

### 2. Configure Credentials
You'll need to connect the following accounts in n8n:

- **Google Sheets OAuth2** — for appending rows to your spreadsheet
- **Gmail OAuth2** — for sending confirmation emails
- **Slack API** — for posting channel notifications

### 3. Update the Google Sheet
- Replace the `documentId` in the **Google Sheets** node with your own spreadsheet ID
- Make sure your sheet has the following columns:
  `Client name`, `Email`, `Project Name`, `Start Date`, `Project Description`, `submittedAt`, `formMode`

### 4. Update the Slack Channel
- In the **Slack** node, update the `channelId` to your desired Slack channel ID

### 5. Activate the Workflow
- Toggle the workflow to **Active**
- Copy the form URL from the **Form Trigger** node and share it with clients

---

## 🔗 Requirements

- [n8n](https://n8n.io/) (self-hosted or cloud)
- Google account with Sheets & Gmail access
- Slack workspace with API access

---

## 📁 Files

| File | Description |
|------|-------------|
| `mail_send.json` | n8n workflow export file |
| `README.md` | This documentation |

---

## 🙋 Use Case

Ideal for freelancers or small agencies who want to streamline new project onboarding — capture client info, log it automatically, and notify the team without any manual work.
