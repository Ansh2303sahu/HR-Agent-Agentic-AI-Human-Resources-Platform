# HR Agent — Agentic AI Human Resources Platform

![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Llama%203.3%20via%20Groq-F55036)
![Cohere](https://img.shields.io/badge/Embeddings-Cohere-39594D)
![Human in the Loop](https://img.shields.io/badge/AI-Human--in--the--Loop-success)

A full-stack **Agentic AI platform for Human Resources operations**. The application combines LLM tool calling, multi-step planning, semantic user memory, controlled workflow execution, human confirmation and audit logging across employee and HR-admin workflows.

Instead of acting as a general chatbot, the assistant can retrieve HR information, prepare structured requests and coordinate real workflows while keeping state-changing operations behind explicit user and administrator approval gates.

---

## Overview

The platform provides one AI assistant for four HR domains:

- **Leave management** — view balances, prepare leave requests and process approvals.
- **Employee profiles** — retrieve personal information and prepare controlled profile updates.
- **HR documents** — request employment, salary, experience, address-proof and NOC letters.
- **Support tickets** — create and manage HR, IT, payroll, benefits and policy conversations.

The assistant chooses between two execution modes:

1. **Single-shot tool calling** for simple requests such as checking a leave balance.
2. **Plan-then-execute orchestration** for complex goals requiring multiple tools.

All mutations follow a controlled pattern:

```text
User request → AI-generated draft → user confirmation → backend validation
→ optional HR approval → database transaction → audit event → notification
```

---

## Key Features

### Agentic tool use

The backend exposes 17 registered tools to the LLM. These tools connect the model to authenticated business operations rather than allowing it to access the database directly.

Representative tools include:

- `getLeaveBalance`
- `draftLeaveRequest`
- `listMyRequests`
- `getMyProfile`
- `draftProfileUpdate`
- `draftDocumentRequest`
- `listMyDocuments`
- `draftTicket`
- `getTicketsAwaitingMyReply`
- `getMyNotifications`
- `rememberThis`
- `recallMemories`

Tool arguments are defined with structured schemas, while backend handlers enforce identity, validation and business rules.

### Multi-step planning

Complex prompts are converted into structured JSON plans. Each step identifies:

- The tool to execute
- Its arguments
- The reason for the step
- Its sequence in the overall workflow

Example:

```json
{
  "plan": [
    {
      "step": 1,
      "action": "getLeaveBalance",
      "args": {},
      "reason": "Check the employee's available leave"
    },
    {
      "step": 2,
      "action": "draftLeaveRequest",
      "args": {
        "leave_type": "ANNUAL",
        "start_date": "2026-10-19",
        "end_date": "2026-10-23",
        "reason": "Diwali week off"
      },
      "reason": "Prepare a leave request for confirmation"
    }
  ]
}
```

Plans are executed sequentially, and progress is streamed to the frontend using Server-Sent Events.

### Long-term semantic memory

The assistant stores user-approved preferences as embeddings and retrieves the most relevant memories for later conversations.

The memory subsystem uses:

- Cohere embeddings
- 384-dimensional vectors
- PostgreSQL with `pgvector`
- Cosine-similarity retrieval
- Per-user filtering
- A user-facing memory inspector for listing and deleting stored memories

Example:

```text
“Remember that I prefer Friday afternoons off.”
```

A later leave-planning request can retrieve this preference and use it as contextual information.

> The current implementation provides semantic **user memory**. Document-based HR-policy RAG is listed in the roadmap and should not be described as implemented yet.

### Human-in-the-loop execution

The AI cannot directly perform sensitive HR mutations.

State-changing workflows require:

1. The AI to prepare a structured draft.
2. The user to review and confirm it.
3. The backend to validate the authenticated user's permissions.
4. An HR administrator to approve organisational actions where required.

This pattern applies to leave requests, profile updates, document requests and tickets.

### Auditing and notifications

Mutations can be recorded with information such as:

- Acting user
- Target entity
- Previous value
- New value
- Timestamp
- AI-assisted flag

The platform also creates notifications for relevant employee and HR-admin events.

### Role-based application

The system supports separate experiences for:

- **Employee users**
- **HR administrators**

Protected routes use JWT authentication and server-side role checks.

---

## Architecture

```mermaid
flowchart TD
    USER[Employee or HR Administrator] --> UI[React + Vite Frontend]
    UI -->|HTTPS / JWT| API[Node.js + Express API]

    API --> AUTH[JWT and Role Middleware]
    AUTH --> AGENT[Agent Runner]

    AGENT --> MODE{Request Complexity}
    MODE -->|Simple| TOOLCALL[Single-Shot Tool Calling]
    MODE -->|Complex| PLANNER[JSON Plan Builder]

    PLANNER --> STREAM[Sequential Plan Executor]
    STREAM -->|SSE Progress| UI

    TOOLCALL --> REGISTRY[17-Tool Registry]
    STREAM --> REGISTRY

    AGENT --> MEMORY[Semantic Memory Service]
    MEMORY --> COHERE[Cohere Embeddings]
    MEMORY --> PGVECTOR[(PostgreSQL + pgvector)]

    REGISTRY --> LEAVE[Leave Workflow]
    REGISTRY --> PROFILE[Profile Workflow]
    REGISTRY --> DOCUMENTS[Document Workflow]
    REGISTRY --> TICKETS[Ticket Workflow]

    LEAVE --> DRAFT[Structured Draft]
    PROFILE --> DRAFT
    DOCUMENTS --> DRAFT
    TICKETS --> DRAFT

    DRAFT --> CONFIRM{User Confirms?}
    CONFIRM -->|No| CANCEL[Cancel Safely]
    CONFIRM -->|Yes| EXECUTE[Validated Backend Route]

    EXECUTE --> APPROVAL{HR Approval Required?}
    APPROVAL -->|Yes| ADMIN[HR Admin Queue]
    APPROVAL -->|No| DB[(PostgreSQL)]
    ADMIN --> DB

    DB --> AUDIT[Audit Log]
    DB --> NOTIFY[Notifications]
```

---

## Request Flow

### Simple request

```text
“How many casual leaves do I have?”
```

1. The frontend submits the message to the agent endpoint.
2. Relevant user memories are retrieved.
3. The LLM selects `getLeaveBalance`.
4. The backend executes the tool with the authenticated employee identity.
5. The assistant returns the structured result.

### Complex request

```text
“Plan my Diwali week off.”
```

1. The frontend routes the prompt to the planning endpoint.
2. The planner produces a JSON tool plan.
3. Each step executes sequentially.
4. User-safe progress updates stream through SSE.
5. The agent returns a leave-request draft.
6. The employee reviews and confirms it.
7. The backend creates the request.
8. HR reviews the request.
9. Approval and balance updates are handled transactionally.
10. Audit and notification records are created.

---

## HR Workflows

### Leave Management

- Retrieve leave balances
- Prepare annual, sick and casual leave requests
- List previous requests
- Submit confirmed requests
- Approve or reject requests through the HR queue
- Update balances transactionally after approval
- Notify affected users

### Profile Management

- Retrieve authenticated employee information
- Prepare field-specific profile changes
- Require user confirmation
- Maintain field-level change history
- Record audit information

### Document Requests

Supported document categories include:

- Employment letter
- Salary letter
- Experience letter
- Address proof
- No Objection Certificate

The employee submits a confirmed request, HR approves it and the application generates a printable document using server-side templates.

### HR Support Tickets

Supported categories include:

- Human Resources
- Information Technology
- Payroll
- Benefits
- Policy

Tickets support threaded replies and a controlled status lifecycle.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS, React Router |
| Backend | Node.js, Express, ES modules |
| Validation | Zod |
| LLM interface | OpenAI-compatible SDK |
| Model | Llama 3.3 70B through Groq |
| Embeddings | Cohere `embed-english-light-v3.0` |
| Database | PostgreSQL |
| Vector search | pgvector with cosine similarity |
| Authentication | JWT and bcrypt |
| Streaming | Server-Sent Events |
| Document generation | PDFKit |
| Hosting design | Vercel, Render and Supabase |

---

## Repository Structure

The application is currently stored inside two nested directories:

```text
HR-Agent-Agentic-AI-Human-Resources-Platform/
└── Hr-Agent-main/
    └── Hr-Agent-main/
        ├── backend/
        │   ├── src/
        │   │   ├── agent/
        │   │   │   ├── planner.js
        │   │   │   ├── runner.js
        │   │   │   ├── systemPrompt.js
        │   │   │   └── tools.js
        │   │   ├── db/
        │   │   ├── middleware/
        │   │   ├── routes/
        │   │   ├── services/
        │   │   └── server.js
        │   ├── package.json
        │   └── package-lock.json
        ├── frontend/
        │   ├── public/
        │   ├── src/
        │   │   ├── api/
        │   │   ├── auth/
        │   │   ├── components/
        │   │   ├── pages/
        │   │   └── App.jsx
        │   ├── package.json
        │   └── vite.config.js
        └── README.md
```

For a cleaner repository, move `backend`, `frontend` and this README to the repository root in a future cleanup commit.

Recommended target:

```text
HR-Agent-Agentic-AI-Human-Resources-Platform/
├── backend/
├── frontend/
├── README.md
├── LICENSE
└── .gitignore
```

---

## Local Setup

### Prerequisites

Install or create:

- Node.js 20 or later
- A PostgreSQL database
- The PostgreSQL `vector` extension
- A Groq API key
- A Cohere API key
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Ansh2303sahu/HR-Agent-Agentic-AI-Human-Resources-Platform.git
cd HR-Agent-Agentic-AI-Human-Resources-Platform/Hr-Agent-main/Hr-Agent-main
```

### 2. Configure PostgreSQL and pgvector

In the Supabase SQL editor or your PostgreSQL console:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### 3. Configure the backend

```bash
cd backend
npm install
```

Create a `.env` file:

```env
PORT=4000

JWT_SECRET=replace_with_a_long_random_secret
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE

OPENAI_API_KEY=gsk_your_groq_key
OPENAI_BASE_URL=https://api.groq.com/openai/v1
OPENAI_MODEL=llama-3.3-70b-versatile

COHERE_API_KEY=your_cohere_key
COHERE_EMBED_MODEL=embed-english-light-v3.0

FRONTEND_URL=http://localhost:5173
```

Do not commit `.env`.

Seed the database:

```bash
npm run seed
```

Start the backend:

```bash
npm run dev
```

The API should run at:

```text
http://localhost:4000
```

Health check:

```bash
curl http://localhost:4000/health
```

### 4. Configure the frontend

Open a second terminal:

```bash
cd HR-Agent-Agentic-AI-Human-Resources-Platform/Hr-Agent-main/Hr-Agent-main/frontend
npm install
```

Create a frontend `.env` file:

```env
VITE_API_URL=http://localhost:4000
```

Start the application:

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

---

## Example Prompts

| Prompt | Demonstrated capability |
|---|---|
| `How many casual leaves do I have?` | Single tool lookup |
| `Plan my Diwali week off.` | Multi-step planning |
| `I need an experience letter for a new job.` | Document request draft |
| `My last paycheck was missing the WFH allowance.` | Payroll-ticket classification and drafting |
| `Remember that I prefer Friday afternoons off.` | Long-term semantic memory |
| `Give me a complete overview of my account.` | Multi-tool orchestration |
| `Update my emergency contact number.` | Profile-update approval flow |

---

## Security and Safety Design

The current architecture includes several important controls:

- The browser does not connect directly to the LLM, embedding provider or database.
- Protected routes verify JWTs on the server.
- Role checks are enforced by middleware.
- Tools execute with the authenticated user's identity.
- User-memory searches are scoped by `user_id`.
- State-changing tools return drafts rather than mutating data immediately.
- Explicit confirmation is required before writes.
- HR approval is required for selected organisational workflows.
- Transactional database operations protect related state updates.
- Audit records capture AI-assisted changes.
- Express rate limiting reduces request abuse.

### Important production limitations

Before handling real employee data, the platform would still require:

- Managed secret storage
- Stronger session controls
- PII detection and redaction
- Prompt-injection testing
- Data-retention and deletion policies
- Encryption and access reviews
- Centralised audit-log storage
- Security testing
- Privacy and employment-law review
- Formal model-risk and human-oversight processes

This repository should be treated as a portfolio and learning system, not as a production HR information system.

---

## Current Scope and Roadmap

| Capability | Status |
|---|---|
| LLM function calling | Implemented |
| Multi-step JSON planning | Implemented |
| Sequential tool execution | Implemented |
| Semantic user memory | Implemented |
| Human confirmation gates | Implemented |
| HR-admin approval workflow | Implemented |
| JWT and role-based access | Implemented |
| Audit logging | Implemented |
| Server-Sent Events | Implemented |
| HR-policy document RAG | Planned |
| LangGraph orchestration | Planned |
| Specialised compliance/review agents | Planned |
| PII detection and redaction | Planned |
| Prompt-injection defences | Planned |
| Agent and RAG evaluation harness | Planned |
| OpenTelemetry tracing | Planned |
| Token and cost monitoring | Planned |
| Docker Compose | Planned |
| Automated CI/CD tests | Planned |

### Planned enterprise AI upgrades

- [ ] Ingest synthetic HR policies from PDF and Markdown files
- [ ] Implement chunking, embeddings, pgvector indexing and citations
- [ ] Add hybrid semantic and keyword policy retrieval
- [ ] Add retrieval-relevance and faithfulness evaluation
- [ ] Add LangGraph checkpoints and resumable approval workflows
- [ ] Split orchestration into triage, policy, compliance and review agents
- [ ] Add PII detection and configurable redaction
- [ ] Add prompt-injection detection for retrieved documents
- [ ] Add structured LLM-output validation
- [ ] Add OpenTelemetry request and tool traces
- [ ] Track model latency, token use and estimated cost
- [ ] Add unit, integration, adversarial and approval-compliance tests
- [ ] Add Docker Compose and GitHub Actions

---

## Suggested Evaluation Metrics

Future evaluation should measure:

| Metric | Purpose |
|---|---|
| Intent accuracy | Correct HR workflow selection |
| Tool-selection accuracy | Correct tool chosen for each task |
| Plan validity | Generated steps satisfy workflow constraints |
| Task-completion rate | End-to-end successful workflows |
| Approval compliance | No sensitive action bypasses confirmation |
| Retrieval relevance | Policy passages match the request |
| Citation correctness | Generated claims are supported |
| Faithfulness | No unsupported HR-policy statements |
| PII leakage rate | Sensitive information remains protected |
| Injection resistance | Malicious document instructions are ignored |
| P95 latency | Production responsiveness |
| Token usage | Cost and efficiency monitoring |

---

## Attribution

This repository is based on the open-source project:

- **Original project:** [neevvvv/Hr-Agent](https://github.com/neevvvv/Hr-Agent)
- **Original author:** Neev Sahu
- **Adaptation repository:** [Ansh2303sahu/HR-Agent-Agentic-AI-Human-Resources-Platform](https://github.com/Ansh2303sahu/HR-Agent-Agentic-AI-Human-Resources-Platform)

The current codebase retains substantial functionality and structure from the original project. Any new features should be documented in commit history and described separately as adaptations or extensions.

Before redistribution, add and preserve the upstream licence file and notices. Do not remove original attribution.

---

## Maintainer

**Ansh Sahu**

- GitHub: [Ansh2303sahu](https://github.com/Ansh2303sahu)

---

## Disclaimer

This project uses synthetic or demonstration HR records and is intended for learning, portfolio presentation and software experimentation. It is not designed to process real employee data or make autonomous employment decisions.

AI-generated recommendations must remain subject to authorised human review.
