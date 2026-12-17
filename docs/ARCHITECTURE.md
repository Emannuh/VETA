# VETA Connect Architecture

VETA Connect is a server-rendered Django application that connects TVET trainees with opportunities, mentors, scholarships, freelance clients and recognition for their project work. Claude (Anthropic) powers the AI features.

---

## System overview

```mermaid
flowchart LR
    subgraph Users
        TR["Trainees"]
        TN["Trainers"]
        PT["Partners and employers"]
        CL["Freelance clients"]
    end

    TR --> APP
    TN --> APP
    PT --> APP
    CL --> APP

    subgraph RW["Railway"]
        APP["Django 4.2 + Gunicorn<br/>veta_connect"]
        DB[("PostgreSQL<br/>via DATABASE_URL")]
        APP --> DB
    end

    APP -- "ANTHROPIC_API_KEY" --> AI["Anthropic API<br/>Claude"]
    APP --> ST["WhiteNoise<br/>static files"]
```

Locally the app falls back to SQLite when `DATABASE_URL` is not set.

## Application layer

| App | Responsibility |
|---|---|
| `accounts` | Custom user model `StudentUser`, registration, login, profiles, dashboards, QR code for a public profile |
| `projects` | Trainee project portfolios, images, AI project summaries, trainer evaluations, recognition badges, leaderboard |
| `opportunities` | Jobs and internships, applications, AI opportunity matching, AI cover letters |
| `services` | Freelance client requests, proposals and tracking |
| `mentorship` | Mentor search and requests |
| `scholarships` | Scholarship listings |
| `core` | Shared helpers: text processing and keyword matching, caching, analytics, notifications, permissions, validators |

```mermaid
flowchart TB
    REQ["Request"] --> MW["Middleware<br/>security, WhiteNoise, sessions,<br/>CSRF, auth, clickjacking"]
    MW --> URLS["veta_connect/urls.py"]
    URLS --> H["/ home"]
    URLS --> A["/accounts/"]
    URLS --> P["/projects/"]
    URLS --> O["/opportunities/"]
    URLS --> M["/mentorship/"]
    URLS --> S["/scholarships/"]
    URLS --> SV["/services/"]
    P --> AIC["AI client<br/>only when key is set"]
    O --> AIC
```

## AI features

```mermaid
sequenceDiagram
    autonumber
    actor T as Trainee
    participant V as Django view
    participant DB as Database
    participant C as Claude

    T->>V: Open AI match on /opportunities/
    V->>DB: Load trainee profile and open opportunities
    V->>V: Build prompt
    V->>C: messages.create
    C-->>V: Ranked matches with reasons
    V->>V: Parse matches back to opportunities
    V-->>T: Matched opportunities

    Note over V,C: Same pattern for AI cover letters and<br/>AI project summaries. Without ANTHROPIC_API_KEY<br/>the views show a "not configured" message instead.
```

## Deployment

Configured in `railway.toml` with the Nixpacks builder.

```mermaid
flowchart LR
    GH["Push to GitHub"] --> B["Railway build<br/>Nixpacks"]
    B --> B1["pip install"]
    B1 --> B2["collectstatic"]
    B2 --> B3["migrate"]
    B3 --> B4["ensure_admin"]
    B4 --> RUN["gunicorn veta_connect.wsgi<br/>2 workers, --preload"]
    RUN --> HC{"Health check /"}
    HC -- "fails" --> RS["Restart on failure"]
```

No GitHub Actions workflow is configured yet.
