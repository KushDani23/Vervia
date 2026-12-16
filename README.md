# Vervia

Vervia is an AI-powered mock interview simulator and technical preparation workspace built with a React + Vite frontend, a Node.js + Express backend, MongoDB persistence, and a Python FastAPI + LangGraph AI microservice backed by ChromaDB.

It supports both **Complete Mock Interviews** (covering introduction, projects, experience, core skills, technical concepts, workplace scenarios, and HR) and **Section-Based Practice** across 17 technical categories as well as custom candidate-defined topics.

---

## Tech Stack

| Layer | Technologies | Default Port |
| :--- | :--- | :--- |
| **Frontend** | React, Vite, Tailwind CSS, Framer Motion, Lucide Icons | `5173` |
| **Backend API** | Node.js, Express, Mongoose, JWT, bcrypt, Nodemailer | `5000` |
| **AI Microservice** | Python, FastAPI, LangGraph, LangChain, Groq LLM, ChromaDB, PyMuPDF | `8000` |
| **Database** | MongoDB | `27017` |

---

## Repository Structure

```text
Vervia/
├── .github/workflows/ci.yml   # CI workflow
├── AIService/                 # FastAPI + LangGraph + ChromaDB AI microservice
│   ├── app/                   # API routes, schemas, interview graph, vector store
│   ├── role_definitions/      # Role configuration JSONs
│   ├── role_knowledge/        # Curated role knowledge bases
│   ├── scripts/               # Pipeline & load test scripts
│   ├── tests/                 # Python unit tests
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
├── backend/                   # Node.js / Express REST API & auth server
│   ├── src/
│   │   ├── config/            # DB & environment configuration
│   │   ├── controllers/       # Auth, OAuth, interview, resume & JD handlers
│   │   ├── emails/templates/  # HTML email templates (OTP, alerts)
│   │   ├── middleware/        # Auth, role authorization, rate limiting
│   │   ├── models/            # User, InterviewSession, Resume, JobDescription
│   │   ├── oauth/             # OAuth 2.0 (PKCE + OIDC) service & providers
│   │   ├── routes/            # Express route definitions
│   │   ├── services/          # Auth, email, and AIService HTTP client
│   │   ├── utils/             # JWT & OTP helpers
│   │   └── validators/        # Request validation
│   ├── scripts/               # E2E audit & k6 load test scripts
│   └── tests/                 # Unit & integration tests
└── frontend/                  # React + Vite web application
    ├── cypress/               # E2E test configuration
    └── src/
        ├── components/        # Dashboard, session setup, layout, interview UI
        ├── constants/         # Interview & 17-category section definitions
        ├── context/           # AuthContext & ThemeContext
        ├── data/              # Adaptive interview helpers
        ├── hooks/             # Custom React hooks
        ├── lib/               # API client, section recommender, validators
        └── pages/             # Landing, auth, setup, live interview, results, history
```

---

## Key Features

### 1. Dual Interview Practice Modes
- **Complete Interview**: Structured 7-section mock interview covering introduction, projects, experience, skills, technical fundamentals, workplace scenarios, and HR.
- **Section-Based Practice**: Targeted preparation across **17 technical categories** (DSA, System Design, JavaScript, React, Node.js, Full Stack, DBMS & SQL, OS, Computer Networks, AI/ML/LLM/RAG, Cloud & DevOps, Cybersecurity, Software Engineering & Testing, Java & Spring Boot, PHP & Laravel, Scenario-Based Outages, and General/HR) plus arbitrary **custom topics**.
- **Smart Section Recommender**: Suggests relevant sections on the client based on target role, resume skills, and job description.

### 2. RAG-Grounded Question Generation & Evaluation
- **Document Extraction**: FastAPI service extracts structured data from uploaded PDF/text resumes and job descriptions (`PyMuPDF` + `LangChain` + `ChatGroq`) and indexes chunks in **ChromaDB** (`Vervia_resumes`, `Vervia_jds`, `Vervia_role_kb`).
- **Adaptive Interview Graph**: Plans per-section question budgets, generates section-scoped question batches, makes runtime follow-up decisions (`FOLLOW_UP`, `NEXT_PRIMARY`, `NEXT_SECTION`), and evaluates completed sessions across a 5-dimension rubric with section-wise scorecards.
- **Printable Reports & History**: Supports downloadable HTML/PDF evaluation reports and mode-filterable interview history.

### 3. Authentication & Security
- **Email/Password Auth**: `bcrypt` password hashing, `HS256` JWTs, server-side logout revocation, `tokenVersion` invalidation, and active-user DB checks on protected routes.
- **OTP Password Reset**: Cryptographically secure 6-digit OTPs stored as SHA-256 hashes with email delivery.
- **OAuth 2.0 / OIDC**: Google Sign-In with PKCE (`S256`), single-use `state` validation, OIDC `nonce` verification against Google JWKS (`RS256`), and single-use handoff tickets.

---

## System Architecture

```mermaid
flowchart TD
    subgraph Client ["Frontend (React + Vite - Port 5173)"]
        UI["Workspace & Setup (/customize, /review)"]
        Live["Live Interview (/interview/:id)"]
        Results["Scorecards & History (/results/:id, /history)"]
    end

    subgraph Backend ["Backend API (Node.js / Express - Port 5000)"]
        Auth["Auth & OAuth Controller"]
        Interview["Interview Controller & Validators"]
        AIClient["AIService HTTP Client"]
    end

    subgraph DB ["MongoDB (Port 27017)"]
        Collections[("Users, InterviewSessions,\nResumes, JobDescriptions")]
    end

    subgraph AI ["FastAPI AI Microservice (Port 8000)"]
        Graph["LangGraph Interview Engine\n(Blueprint, Batch, Follow-Up, Evaluate)"]
        Chroma[("ChromaDB Vector Store")]
    end

    UI --> Interview
    Live --> Interview
    Results --> Interview
    UI --> Auth

    Auth --> Collections
    Interview --> Collections
    Interview --> AIClient

    AIClient -- "POST /interview/plan-blueprint" --> Graph
    AIClient -- "POST /interview/section-batch" --> Graph
    AIClient -- "POST /interview/decide-followup" --> Graph
    AIClient -- "POST /interview/evaluate-session" --> Graph
    Graph -. "RAG Retrieval" .-> Chroma
```

---

## OAuth 2.0 / OIDC Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend (5173)
    participant B as Backend (5000)
    participant O as Google OAuth
    participant DB as MongoDB

    U->>F: Click "Continue with Google"
    F->>B: GET /api/auth/oauth/google
    B->>B: Generate state, PKCE (S256), and nonce
    B-->>F: 302 Redirect to Google
    U->>O: Authenticate & consent
    O-->>B: GET /api/auth/oauth/google/callback?code=...&state=...
    B->>B: Validate single-use state
    B->>O: Exchange code + code_verifier for tokens
    O-->>B: access_token + id_token
    B->>B: Verify ID token (JWKS RS256, iss, aud, exp, nonce)
    B->>DB: Resolve or create User
    B-->>F: 302 Redirect /login?oauth_ticket=...
    F->>B: POST /api/auth/oauth/exchange { ticket }
    B-->>F: { success: true, token, user }
```

---

## API Reference

### Authentication (`/api/auth`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public (Rate Limited) | Register a new user and issue JWT |
| `POST` | `/api/auth/login` | Public (Rate Limited) | Authenticate credentials and issue JWT |
| `GET` | `/api/auth/me` | Bearer JWT | Fetch current user profile |
| `POST` | `/api/auth/logout` | Bearer JWT | Revoke active session token |
| `POST` | `/api/auth/forgot-password` | Public (Rate Limited) | Send 6-digit password reset OTP email |
| `POST` | `/api/auth/verify-reset-otp` | Public | Verify OTP and return `resetToken` |
| `POST` | `/api/auth/reset-password` | Public | Reset password and bump `tokenVersion` |

### Interviews (`/api/interview`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/interview/start` | Bearer JWT | Start a `complete` or `selected_sections` session |
| `POST` | `/api/interview/followup` | Bearer JWT | Submit answer and advance interview turn |
| `POST` | `/api/interview/skip` | Bearer JWT | Skip current question |
| `GET` | `/api/interview/:sessionId/active` | Bearer JWT | Get active session state and progress |
| `GET` | `/api/interview/:sessionId/report` | Bearer JWT | Get final scorecard and section-wise evaluations |
| `POST` | `/api/interview/:sessionId/retry-evaluation` | Bearer JWT | Retry post-session evaluation |
| `GET` | `/api/interview/history` | Bearer JWT | List paginated sessions (filterable by `practiceMode`, `status`) |
| `GET` | `/api/interview/:sessionId/pdf` | Bearer JWT | Download printable HTML/PDF report |

### AI Microservice (`http://127.0.0.1:8000`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/interview/plan-blueprint` | Plan per-section question budgets |
| `POST` | `/interview/section-batch` | Generate ordered primary questions for a section |
| `POST` | `/interview/decide-followup` | Decide `FOLLOW_UP`, `NEXT_PRIMARY`, or `NEXT_SECTION` |
| `POST` | `/interview/evaluate-session` | Score full transcript and produce section summaries |
| `POST` | `/interview/validate-context` | Validate candidate fit against role and JD |

---

## Local Setup

### Prerequisites
- **Node.js** 18+ (20+ recommended)
- **Python** 3.10+
- **MongoDB** running locally on `mongodb://127.0.0.1:27017`

### 1. Backend
```bash
cd backend
npm install
cp .env.example .env
# Configure MONGO_URI, JWT_SECRET, AI_SERVICE_URL, and optional OAuth/SMTP values
npm run dev
```
Runs at `http://localhost:5000`.

### 2. AI Microservice
```bash
cd AIService
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8000
```
Runs at `http://127.0.0.1:8000`.

### 3. Frontend
```bash
cd frontend
npm install
npm run dev
```
Runs at `http://127.0.0.1:5173`.

---

## Testing & Verification

```powershell
# Backend unit tests
cd backend
node --test --test-concurrency=1 tests/unit/*.test.js

# Backend integration tests (requires MongoDB at mongodb://127.0.0.1:27017/Vervia_test)
npm test

# Frontend production build
cd ..\frontend
npm run build

# AI Service unit tests
cd ..\AIService
python -m unittest discover -s tests -p "test_*.py" -v
```
