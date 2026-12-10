# Better Assistant Final Report

## Project summary

Better Assistant is a private place to keep track of your assignments, emails, and calendar. Set up automations, ask it questions about your stuff, and see what’s most important at a glance on dashboards you can customize.

## System architecture

```mermaid
flowchart TB
    owner[Owner's browser]

    subgraph host[Private host]
        web[React web app<br/>Dashboards, search, chat, and approvals]
        api[TypeScript API<br/>Sign-in, permissions, and assistant tools]
        worker[DBOS worker<br/>Syncs and scheduled automations]
        db[(PostgreSQL<br/>Imported data, app data, and workflow state)]
        files[(Local attachments)]

        web <-->|Requests and results| api
        api -->|Starts and tracks jobs| worker
        api <-->|Reads and saves app data| db
        worker <-->|Saves imports and job progress| db
        api -->|Serves attachments| files
        worker -->|Stores attachments| files
    end

    owner -->|Private HTTPS via Tailscale| web
    sources[Canvas and Gmail] -->|Assignments and email| worker
    calendar[Google Calendar] -->|Events| worker
    worker -->|Authorized event changes| calendar
    api <-->|Prompts and replies| model[Configured AI model]
    worker <-->|Scheduled AI requests| model
```

Dashboards and search read from the local database. The assistant can look up permitted data through server-side tools. Calendar changes go through server-side permission checks and require approval by default.

## Demo

*Demo video or GIF coming soon.*
