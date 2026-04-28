# Alex - Agentic Learning Equities eXplainer

## Multi-agent enterprise-grade SaaS financial planner

![Alex project banner](assets/alex.png)

Alex is a production-focused, multi-agent financial planning platform. It combines a Next.js frontend, a serverless API layer, and a collaborative agent backend that analyzes portfolios, generates visual insights, and projects retirement outcomes.

## Application Architecture

```mermaid
graph TB
    U[User] --> FE[Next.js Frontend + Clerk]
    FE --> API[FastAPI on Lambda]
    API --> Q[SQS Job Queue]
    Q --> P[Planner Agent Orchestrator]

    P --> DB[(Aurora Serverless v2 + Data API)]
    P --> V[(S3 Vectors Knowledge Base)]

    P --> T[Tagger Sub-agent]
    P --> R[Reporter Sub-agent]
    P --> C[Charter Sub-agent]
    P --> RT[Retirement Sub-agent]

    T --> DB
    R --> DB
    C --> DB
    RT --> DB

    E[EventBridge Schedule] --> RS[Researcher Agent]
    RS --> B[Browser MCP Tools]
    RS --> V

    DB --> API
    API --> FE
```

## How The Agents And Sub-agents Work

### 1) Planner is the orchestrator
- The Planner receives a portfolio analysis job from the queue.
- It checks job state and portfolio context in the database.
- It decides which specialist agents to call and in what order.

### 2) Specialized sub-agents do focused tasks
- `Tagger`: enriches unknown instruments with classifications (asset class, region, sector).
- `Reporter`: generates the narrative portfolio analysis and recommendations.
- `Charter`: creates chart-ready JSON payloads for the frontend.
- `Retirement`: runs retirement projections and long-horizon planning analysis.

These sub-agents are invoked by the Planner and can run in parallel when their work is independent, which reduces total job latency.

### 3) Independent Researcher continuously improves context
- The `Researcher` is not called by the Planner during each request.
- It runs on a schedule (EventBridge), performs web research via browser tools, and writes findings to S3 Vectors.
- The Planner later retrieves relevant vector context to ground user-facing analyses in fresh market intelligence.

### 4) End-to-end flow
- User requests analysis in the frontend.
- API enqueues a job.
- Planner orchestrates sub-agents and aggregates their outputs.
- Results are persisted in the database and returned to the UI.

## Repository Structure

1. `guides` - step-by-step deployment and architecture documentation
2. `backend` - agent services, shared database layer, and API code
3. `frontend` - Next.js application integrated with Clerk authentication
4. `terraform` - independent infrastructure modules per guide
5. `scripts` - deployment, local run, and teardown scripts
