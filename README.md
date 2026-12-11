# Better Assistant Final Report

[Time report](PROJECT-LOG.md) · [Original proposal](db_project_proposal.md)

## Project summary

Better Assistant is a private place to keep track of your assignments, emails, and calendar. Set up automations, ask it questions about your stuff, and see what’s most important at a glance on dashboards you can customize.

## Demo

https://github.com/user-attachments/assets/f3a3fbb5-d800-4a43-81bb-6c5fdb1beab8

## Why I built it

I like being able to ask an AI assistant a quick question, but I don’t feel comfortable connecting my bank account or sharing my grades with the companies offering those assistants. I wanted a privacy-focused, self-hosted version where I could choose where my data is sent and how it’s stored. I also wanted a dashboard because sometimes it’s easier to glance at a chart, graph, or snippet than to ask a chatbot every time.

## How Better Assistant uses AI

Better Assistant uses AI as a chat assistant that I can talk to through web chat or iMessage. Pipelines can also use general-purpose classifier models like Jev. For my backend, I used Azure AI Foundry to host the LLM, and I mostly used Terra 6.2.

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

### Calendar approval flow

```mermaid
sequenceDiagram
    actor Owner
    participant Web as Better Assistant web app
    participant API as Assistant API
    participant Worker as DBOS worker
    participant Calendar as Google Calendar

    Owner->>Web: Ask the assistant to add an event
    Web->>API: Send chat request
    API-->>Web: Return proposed calendar change
    Web-->>Owner: Show event details for review

    alt Owner approves
        Owner->>Web: Approve the change
        Web->>API: Submit approval
        API->>Worker: Queue the calendar action
        Worker->>Calendar: Send the event creation request
        Calendar-->>Worker: Return the result
        Worker->>Worker: Save the action result
        Web->>API: Request the latest action status
        API-->>Web: Return the action status
    else Owner rejects
        Owner->>Web: Reject the change
        Web->>API: Submit rejection
        API-->>Web: Confirm rejection
    end
```

## Failover, scaling, performance, authentication, and concurrency

I built this to run for one owner on one machine, so I haven’t set up horizontal scaling, automatic failover, or automated backups. If a container stops unexpectedly, Docker can restart it, and PostgreSQL keeps its data on a persistent volume. DBOS stores workflow state in PostgreSQL so the worker can recover pending work after a restart. If the host goes down, the app is unavailable until I bring it back up. Dashboards and search read from the local database, and PostgreSQL has full-text indexes for assignment and source-item search. The web app is behind private Tailscale HTTPS and has its own owner password and session cookie. The worker runs one ingestion job at a time and up to two jobs in each of the pipeline and action queues. PostgreSQL also prevents two imports for the same Canvas or Google connection from being queued or running at the same time.

## How I used AI to build it

I experimented with relying more heavily on agents, which helped me iterate faster. I used T3 Code to spin up different sub-agents and quickly try different models. I mostly used Codex, along with DeepSeek Flash 4.1 through OpenCode. It still took time to get everything working the way I wanted. I spent most of that time refining the app to match my taste and describing more clearly how it should behave. When I left those details vague, it made the code harder to build on later.

## Key learnings

1. **AI-driven development can create a lot of slop.** My goal was to build something quickly without spending too much time looking at the code. I’m happy with what I built, but I left parts of the system design underdeveloped. As I added features, I realized that some of my earlier specs were too vague, which made the system harder to extend. I’ll need to spend some time cleaning up the code structure so it’s easier to read and work with.
2. **Docker can save a lot of time.** I used three separate Docker containers for this project. That made it easy to deploy different versions of the code with separate database configurations.
3. **Agent-driven development is pretty cool.** I experimented with relying more heavily on agents, which helped me iterate faster. It still took time to get everything working the way I wanted. I spent most of that time refining the app to match my taste and describing more clearly how it should behave.
