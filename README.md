<div align="center">

# CodeAutoSpy

### AI-Powered CI/CD Failure Detection and Auto-Fix Agent

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-Backend-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Gemini](https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Prisma-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-Bull_Queue-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)

**Detect. Analyze. Fix. Automate.**

An AI-assisted service that monitors GitHub Actions, analyzes failed workflow logs, generates potential code fixes with Google Gemini, and creates Pull Requests for developer review.

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Setup](#getting-started) · [Project Structure](#project-structure)

</div>

---

## Overview

CodeAutoSpy receives GitHub webhook events, records failure information, analyzes workflow logs, retrieves relevant source code, and asks Gemini to produce a reviewable fix.

The system uses:

- GitHub webhook delivery and Octokit for repository operations
- Google Gemini for log analysis and code generation
- PostgreSQL and Prisma for persistence
- Redis and Bull for asynchronous processing
- Discord and Slack webhooks for notifications
- Confidence thresholds and protected paths for safety

## Features

- Detects GitHub Actions workflow failures through webhooks
- Parses and analyzes build logs across supported languages
- Retrieves the affected source files from GitHub
- Generates fixes with Google Gemini
- Creates branches and Pull Requests through Octokit
- Creates Issues when a fix is not confident enough for a PR
- Stores failure events and fix attempts in PostgreSQL
- Tracks success patterns and repository configuration
- Sends Discord and Slack notifications
- Applies rate limits, protected paths, and confidence thresholds

## Architecture

```mermaid
flowchart TD
    A[Code push] --> B[GitHub Actions]
    B --> C{Workflow job or run result}
    C -->|Failure| D[GitHub webhook]
    D --> E[Express webhook listener]
    E --> F[Redis + Bull queue]
    F --> G[Scout agent]
    G --> H[Gemini log analysis]
    H --> I[Retriever agent]
    I --> J[Source code from GitHub]
    J --> K[Surgeon agent]
    K --> L[Gemini fix generation]
    L --> M{Confidence and protected paths}
    M -->|High confidence| N[Create branch and Pull Request]
    M -->|Low confidence| O[Create review Issue]
    N --> P[Discord or Slack notification]
    O --> P
    P --> Q[Developer review]
```

## Processing Pipeline

| Stage | Responsibility |
|---|---|
| Detection | Receives and validates GitHub webhook events. |
| Scout | Extracts failure details and identifies the likely broken file. |
| Retriever | Loads relevant source and package files from GitHub. |
| Surgeon | Generates and validates a proposed code fix with Gemini. |
| Operator | Applies safety checks and creates a PR or review Issue. |
| Notification | Sends Discord or Slack updates. |
| Persistence | Records the failure, fix attempt, notification, and repository state. |

## Technology Stack

| Area | Technology |
|---|---|
| Runtime | Node.js 18+, ES modules |
| Server | Express.js |
| AI | Google Gemini API |
| Repository API | GitHub REST API, Octokit |
| Database | PostgreSQL, Prisma ORM |
| Queue | Redis, Bull |
| Notifications | Discord webhooks, Slack webhooks |
| Validation | Zod |
| Logging | Winston |
| Testing | Jest, Supertest |
| Containerization | Docker Compose |

## Getting Started

### Prerequisites

- Node.js 18 or newer
- PostgreSQL
- Redis
- A GitHub personal access token
- A Google Gemini API key

### Installation

```bash
git clone https://github.com/hariharan-r06/CodeAutoSpy.git
cd CodeAutoSpy
npm install
```

### Environment Configuration

Create a local `.env` file from the provided template:

```bash
cp .env.example .env
```

Configure the required values:

```dotenv
GITHUB_TOKEN=ghp_your_github_personal_access_token
GITHUB_WEBHOOK_SECRET=your_webhook_secret
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=postgresql://user:password@localhost:5432/codeautopsy
DIRECT_URL=postgresql://user:password@localhost:5432/codeautopsy
REDIS_URL=redis://localhost:6379
PORT=3000
NODE_ENV=development
```

Optional notification and policy values are documented in `.env.example`.

### Database Setup

```bash
npm run db:generate
npm run db:push
```

### Run the Application

With PostgreSQL and Redis running locally:

```bash
npm run dev
```

Or start the available compose services:

```bash
npm run docker:up
```

The Docker Compose file includes PostgreSQL and Redis services. The application image references a root `Dockerfile`, so a Dockerfile must be present at the repository root before `docker-compose up` can build the app service.

### Configure the GitHub Webhook

In a GitHub repository:

1. Open **Settings → Webhooks → Add webhook**.
2. Set the Payload URL to `https://your-domain/webhooks/github`.
3. Set the Content type to `application/json`.
4. Enter the same secret used for `GITHUB_WEBHOOK_SECRET`.
5. Select **Workflow jobs** and **Workflow runs** events.

## Available Commands

| Command | Purpose |
|---|---|
| `npm start` | Start the server. |
| `npm run dev` | Start with Nodemon for development. |
| `npm test` | Run Jest tests with coverage. |
| `npm run lint` | Lint the source directory. |
| `npm run db:generate` | Generate the Prisma client. |
| `npm run db:push` | Push the Prisma schema to PostgreSQL. |
| `npm run db:migrate` | Create a development migration. |
| `npm run db:studio` | Open Prisma Studio. |

## Project Structure

```text
CodeAutoSpy/
├── prisma/
│   └── schema.prisma
├── src/
│   ├── agents/
│   │   ├── scout.js
│   │   ├── retriever.js
│   │   ├── surgeon.js
│   │   └── operator.js
│   ├── config/
│   │   ├── ai-provider.js
│   │   ├── database.js
│   │   ├── gemini.js
│   │   └── github.js
│   ├── notifications/
│   ├── prompts/
│   ├── queue/
│   │   └── fix-queue.js
│   ├── utils/
│   ├── webhooks/
│   │   └── github-listener.js
│   └── server.js
├── tests/
│   ├── integration.test.js
│   ├── scout.test.js
│   └── surgeon.test.js
├── docker-compose.yml
├── example-workflow.yml
├── package.json
└── package-lock.json
```

## Safety and Reliability

- Webhook signature verification
- Repository-level rate limiting
- Configurable PR and Issue confidence thresholds
- Protected-path checks
- Duplicate fix-attempt protection
- Bull queue retry handling
- Developer review before proposed fixes are merged
- Winston-based structured logging

## Supported Failure Categories

The source includes parsing and detection for common failures in:

- Python
- JavaScript and TypeScript
- Java
- C and C++
- Go
- Rust
- Docker builds

## Testing

```bash
npm test
```

The test suite contains Scout, Surgeon, and integration coverage.

## Deployment

A `docker-compose.yml` is included for local and VM-based deployment. `railway.json` and `render.yaml` are also included for cloud platform setup.

Before deployment, ensure:

- PostgreSQL and Redis remain reachable after the application starts
- Secrets are supplied through the hosting platform
- The GitHub webhook is configured for the deployed URL
- Database migrations or schema pushes are completed
- Notification webhooks are optional

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes and add focused tests.
4. Run `npm test` and `npm run lint`.
5. Open a Pull Request.

## Links

- [GitHub Repository](https://github.com/hariharan-r06/CodeAutoSpy)
- [Developer Profile](https://github.com/hariharan-r06)

---

<div align="center">

Built by **Hariharan R**

CodeAutoSpy — Making CI/CD debugging faster and more reviewable.

</div>
