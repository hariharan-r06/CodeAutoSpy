🔬 CodeAutoSpy – AI-Powered CI/CD Failure Detection & Auto-Fix Agent

<div align="center">"CodeAutoSpy" (https://img.shields.io/badge/CodeAutoSpy-AI%20DevOps%20Agent-blueviolet?style=for-the-badge&logo=robot)

""Node.js" (https://img.shields.io/badge/Node.js-18+-green?style=flat-square&logo=node.js)" (https://nodejs.org/)
""Express" (https://img.shields.io/badge/Express.js-Backend-black?style=flat-square&logo=express)" (https://expressjs.com/)
""Gemini" (https://img.shields.io/badge/Google%20Gemini-AI-blue?style=flat-square&logo=google)" (https://ai.google.dev/)
""PostgreSQL" (https://img.shields.io/badge/PostgreSQL-pgvector-316192?style=flat-square&logo=postgresql)" (https://postgresql.org/)
""Redis" (https://img.shields.io/badge/Redis-Bull%20Queue-DC382D?style=flat-square&logo=redis)" (https://redis.io/)
""Docker" (https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat-square&logo=docker)" (https://docker.com/)

Detect. Analyze. Fix. Automate.

An AI-powered system that detects GitHub Actions failures, analyzes error logs, retrieves similar historical failures, generates code fixes, and creates GitHub Pull Requests for developer review.

</div>---

📌 Overview

CodeAutoSpy is an AI-powered CI/CD failure detection and automated fixing system designed to reduce repetitive debugging work.

When a GitHub Actions workflow fails, developers usually need to inspect logs, identify the root cause, locate the affected code, implement a fix, and rerun the pipeline.

CodeAutoSpy automates this workflow using AI, vector similarity search, asynchronous job processing, and GitHub API integration.

Instead of manually investigating every failure, developers receive AI-generated fixes through GitHub Pull Requests.

🎯 Problem & Solution

Problem| CodeAutoSpy Solution
Manual CI/CD log inspection| Automated error extraction and analysis
Repeated pipeline failures| Historical failure similarity search
Time-consuming debugging| AI-generated code fix suggestions
Manual branch and PR creation| Automated GitHub Pull Requests
Delayed failure notifications| Discord notifications
Repeated debugging effort| Persistent failure and fix memory

---

✨ Key Features

- 🔍 Automated Failure Detection – Monitors GitHub Actions through webhooks.
- 🧠 AI-Powered Log Analysis – Extracts relevant errors and identifies potential root causes.
- 🔎 Vector Similarity Search – Finds similar historical failures and previously accepted fixes.
- 🛠️ AI Fix Generation – Generates code modifications using an LLM.
- 🚀 Automated PR Creation – Creates GitHub branches, commits, and Pull Requests.
- 📢 Discord Notifications – Notifies developers about detected failures and generated fixes.
- ⚡ Asynchronous Processing – Uses Redis and Bull Queue to process failures in the background.
- 🗃️ Persistent Fix Memory – Stores failure patterns and accepted fixes for future retrieval.
- 🛡️ Safe Automation – Supports duplicate prevention, confidence-based decisions, and controlled fix attempts.

---

🏗️ System Architecture

flowchart TD
    A["Developer Pushes Code"] --> B["GitHub Actions"]
    B --> C{"Workflow Status"}
    C -->|Failed| D["GitHub Webhook"]
    D --> E["Express.js Webhook Handler"]
    E --> F["Bull Queue + Redis"]
    F --> G["Failure Log Extraction"]
    G --> H["Error Analysis"]
    H --> I["Generate Error Embedding"]
    I --> J["PostgreSQL + pgvector"]
    J --> K["Retrieve Similar Failures"]
    K --> L["LLM Fix Generation"]
    L --> M["Fix Validation"]
    M --> N["GitHub API / Octokit"]
    N --> O["Create Pull Request"]
    O --> P["Discord Notification"]
    P --> Q["Developer Review"]
    Q --> R["Accepted Fix Memory"]

---

🤖 AI Processing Pipeline

CodeAutoSpy follows a multi-stage processing pipeline.

Stage| Responsibility
1. Detection| Receives GitHub Actions failure events through webhooks.
2. Extraction| Extracts relevant error messages instead of processing unnecessary log content.
3. Embedding| Converts error information into vector embeddings using "nomic-embed-text".
4. Retrieval| Searches PostgreSQL pgvector for similar historical failures and fixes.
5. Generation| Uses an LLM to analyze the error and generate a suggested code fix.
6. PR Creation| Uses GitHub API and Octokit to create branches, commits, and Pull Requests.
7. Learning| Stores accepted fixes as reusable failure-resolution memory.

🧠 AI & Retrieval Workflow

The system combines semantic retrieval with LLM-based code generation.

1. Extract the relevant error message from the failed workflow.
2. Generate an embedding for the error using "nomic-embed-text".
3. Perform vector similarity search in PostgreSQL using pgvector.
4. Retrieve relevant historical failures and their accepted fixes.
5. Provide the error context, source code, and retrieved examples to the LLM.
6. Generate a structured fix suggestion.
7. Process the response and prepare the GitHub Pull Request.
8. Store accepted fixes for future retrieval.

---

🧰 Technology Stack

Backend Development

Technology| Purpose
Node.js| Backend runtime
Express.js| REST API and webhook handling
JavaScript| Application development
Prisma ORM| Database operations
Octokit| GitHub API integration

AI & Machine Learning

Technology| Purpose
Google Gemini API| AI-based failure analysis and fix generation
Ollama| Local LLM experimentation and inference
DeepSeek-Coder| Code generation and debugging assistance
nomic-embed-text| Text embedding generation
Vector Similarity Search| Retrieval of similar failures and fixes
Prompt Engineering| Structured AI responses

Database & Background Processing

Technology| Purpose
PostgreSQL| Persistent application data
pgvector| Vector storage and similarity search
Redis| Background job storage
Bull Queue| Asynchronous job processing
Prisma| Database schema and ORM

Frontend & Infrastructure

Technology| Purpose
React.js| Monitoring dashboard
Vite| Frontend development
Docker| Containerization
Docker Compose| Service orchestration
GitHub Actions| CI/CD workflow integration
Discord Webhooks| Failure and fix notifications

---

⚙️ How It Works

Step 1 – Failure Detection

A developer pushes code to GitHub. GitHub Actions executes the configured workflow. If the workflow fails, GitHub sends a webhook event to CodeAutoSpy.

Step 2 – Background Processing

The Express.js webhook handler receives the event and adds a processing job to Bull Queue, backed by Redis.

Step 3 – Error Extraction

The system retrieves the relevant failure logs and extracts the actual error message to avoid processing unnecessary log data.

Step 4 – Historical Failure Retrieval

The error is converted into an embedding using "nomic-embed-text". PostgreSQL pgvector searches for semantically similar failures and previously accepted fixes.

Step 5 – AI-Based Fix Generation

The retrieved context and relevant source code are provided to the configured LLM to generate a potential code fix.

Step 6 – GitHub Pull Request

The backend uses Octokit to create a branch, commit the proposed changes, and open a Pull Request for developer review.

Step 7 – Fix Memory

When a generated Pull Request is merged, the system records its accepted status and associated fix information for future retrieval.

---

🛡️ Reliability & Safety Mechanisms

Mechanism| Purpose
Asynchronous Job Processing| Prevents long-running AI operations from blocking webhook handling
Job Lock Management| Handles long-running background tasks
Duplicate PR Prevention| Avoids creating multiple Pull Requests for the same failure
Structured AI Responses| Helps process generated fixes consistently
Retry Handling| Manages temporary processing failures
Fix Memory| Reuses previously accepted solutions
Developer Review| Keeps the final code change reviewable through Pull Requests

---

📊 Project Impact

- Approximately 40% reduction in manual debugging effort in the project evaluation.
- Automated failure detection and error analysis.
- Semantic retrieval of previously encountered failures.
- AI-generated code fix suggestions.
- Automated GitHub Pull Request creation.
- Reusable knowledge through accepted-fix memory.

Impact figures represent the project's observed evaluation, not a universal production benchmark.

---

🧪 Technical Challenge & Solution

Challenge: Duplicate Pull Requests caused by long-running AI operations

During development, local LLM inference on a laptop CPU sometimes exceeded Bull Queue's default 30-second job lock duration.

This caused jobs to be considered stalled and retried, potentially generating duplicate Pull Requests.

Solution:

- Increased the Bull Queue lock duration.
- Configured appropriate Ollama inference timeouts.
- Added idempotency checks using existing FixAttempt records.
- Prevented duplicate fix attempts for the same failure.

This improved the reliability of long-running AI processing.

---

📁 Project Structure

CodeAutoSpy/
│
├── backend/
│   ├── src/
│   │   ├── agents/
│   │   │   ├── scout.js
│   │   │   ├── retriever.js
│   │   │   ├── surgeon.js
│   │   │   └── operator.js
│   │   │
│   │   ├── config/
│   │   ├── queue/
│   │   ├── webhooks/
│   │   ├── notifications/
│   │   ├── utils/
│   │   └── server.js
│   │
│   └── prisma/
│       └── schema.prisma
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       └── App.jsx
│
├── docker-compose.yml
├── package.json
└── README.md

Directory structure is illustrative; adjust it to match the current repository.

---

🚀 Getting Started

Prerequisites

- Node.js 18+
- Docker and Docker Compose
- PostgreSQL with pgvector
- Redis
- GitHub Personal Access Token
- Google Gemini API Key or configured Ollama model

Installation

git clone https://github.com/hariharan-r06/CodeAutoSpy.git

cd CodeAutoSpy

npm install

Environment Configuration

Create a ".env" file:

PORT=3000

GITHUB_TOKEN=your_github_token
GITHUB_WEBHOOK_SECRET=your_webhook_secret

GEMINI_API_KEY=your_gemini_api_key

DATABASE_URL=your_postgresql_connection_string

REDIS_URL=redis://localhost:6379

OLLAMA_BASE_URL=http://localhost:11434

DISCORD_WEBHOOK_URL=your_discord_webhook_url

Configure only the environment variables required by your current implementation.

Start Services

docker-compose up -d

Initialize the database and start the application using the scripts configured in your package.json.

---

🔗 Links

- GitHub Repository: https://github.com/hariharan-r06/CodeAutoSpy
- Developer GitHub: https://github.com/hariharan-r06

---

<div align="center">Built with ❤️ by Hariharan R

CodeAutoSpy – Making CI/CD pipelines smarter through AI-powered automation.

</div>
