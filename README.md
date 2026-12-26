# n8n-client-onboarding-automation
Automated client onboarding workflow in n8n: form submission, duplicate check, shared Google Drive folder, Notion CRM + 4 dated tasks, Slack channel &amp; welcome email.

# Client Onboarding Automation (n8n + Notion + Google Drive + Slack + Gmail)

[docs/images/1_thumbnail.png]

A production-ready client onboarding system that replaces a manual **72-hour process** with an automated workflow finishing in **seconds**. When a new client submits one form, the system checks for duplicates, creates a shared Google Drive folder, logs the client in Notion CRM, creates 4 dated team tasks, opens a dedicated Slack channel, and sends a branded welcome email.

[docs/images/5_before_after.png]

## Workflow Architecture

[docs/images/2_workflow.png]

```mermaid
flowchart LR
    A["On form submission<br/>(n8n Form Trigger)"] --> B["Check Existing Client<br/>(Notion: Companies)"]
    B --> C{"Is New Client?"}
    C -- No --> D["Stop (No Duplicate Created)"]
    C -- Yes --> E["Create Onboarding Folder<br/>(Google Drive)"]
    E --> F["Share Folder<br/>(Google Drive)"]
    F --> G["Add Company & Contact<br/>(Notion CRM)"]
    G --> H["Create 4 Dated Tasks<br/>(Today +2, +3, +5, +7d)"]
    H --> I["Set Drive Link &<br/>Slack Channel Name"]
    I --> J["Create Channel<br/>(Slack)"]
    J --> K["Send Welcome Email<br/>(Gmail)"]
```

## Key Features

- **Single Form Trigger:** Captures Company Name, Contact Name, Email, and Phone.
- **Duplicate Protection:** Checks Notion `Companies` before creating any folder, record, or Slack channel.
- **Shared Google Drive Folder:** Automatically creates and shares `<Company Name> - Onboarding`.
- **Notion CRM Sync:** Populates `Companies`, `Contacts`, and 4 tasks in `Onboarding Tasks` with dynamic deadlines:

| Task | Due Date |
| :--- | :--- |
| Schedule Audit Call | Today + 2 days |
| Set up Access | Today + 3 days |
| Start Implementation | Today + 5 days |
| Start Automation Structure | Today + 7 days |

- **Dedicated Slack Channel:** Formats the company name into a Slack-safe handle (`#client-company-name`).
- **Branded Welcome Email:** Sends `"Welcome aboard - here's what's next"` with next steps, the shared Drive link, and Slack channel details.

## Screenshots

### Notion CRM (Companies, Contacts & Dated Tasks)
[docs/images/3_notion_crm.png]

### Automated Welcome Email
[docs/images/4_welcome_email.png]

## Tech Stack (Free-Tier Friendly)

- **Automation:** n8n (Cloud or self-hosted)
- **Storage:** Google Drive
- **CRM & Tasks:** Notion *(also customizable for Google Sheets)*
- **Communication:** Slack & Gmail

## Get This Built For Your Business

The workflow template is private, but I can set up and customize this entire onboarding system for your team — using **Notion or Google Sheets**, your own form fields, task deadlines, Slack workspace, and branded email copy.

- **Hire me on Fiverr:** [View My Client Onboarding Gig]((https://www.fiverr.com/s/xrE8pmX))
- **Linkedin:** [Zaki Zafar](www.linkedin.com/in/zaki-zafar-799ab0456)
