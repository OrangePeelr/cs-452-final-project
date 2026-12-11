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

## Key learnings

1. **AI-driven development can create a lot of slop.** My goal was to build something quickly without spending too much time looking at the code. I’m happy with what I built, but I left parts of the system design underdeveloped. As I added features, I realized that some of my earlier specs were too vague, which made the system harder to extend. I’ll need to spend some time cleaning up the code structure so it’s easier to read and work with.
2. **Docker can save a lot of time.** I used three separate Docker containers for this project. That made it easy to deploy different versions of the code with separate database configurations.
3. **Agent-driven development is pretty cool.** I experimented with relying more heavily on agents, which helped me iterate faster. It still took time to get everything working the way I wanted. I spent most of that time refining the app to match my taste and describing more clearly how it should behave.
