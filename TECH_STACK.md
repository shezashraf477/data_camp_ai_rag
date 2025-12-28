# Tech Stack & Architecture

## 🏗️ Architecture Pattern
**Monorepo**: We will maintain a clear separation of concerns.
*   **Frontend**: Handles UI and User Session (Login).
*   **Backend (FastAPI)**: The **central gateway**. The frontend will **NOT** write directly to the database or storage. All data mutations (uploads, chats) go through the FastAPI backend to ensure strict business logic and security.

## 🐍 Backend (The Intelligence Layer)
*   **Language**: **Python 3.11+** (The standard for AI/ML).
*   **Framework**: **FastAPI**
    *   *Why?* Native async support (crucial for LLM calls), automatic OpenAPI docs, high performance, and Pydantic integration.
*   **LLM Orchestration**: **LangGraph**
    *   *Why?* It allows us to build **Stateful, Multi-Actor Applications**. Unlike simple chains (DAGs), LangGraph supports **cycles** (loops), which is essential for "Agentic RAG" (e.g., *Retrieval -> Grade Answer -> If bad, Retrieve again*).
    *   *Fit for Scala Devs*: It feels very similar to Finite State Machines (FSM) or Actor Systems.
*   **AI Provider**: **OpenAI API**
    *   *Models*: `gpt-4o` (reasoning), `text-embedding-3-small` (embeddings).
*   **Database (Relational & Vector)**: **Supabase (PostgreSQL + pgvector)**
    *   *Why?* All-in-one backend as a service. It handles Authentication, Database (Users, Chats), and Vector Search in a single, production-grade PostgreSQL instance.
    *   *Auth*: Supabase Auth (replaces custom JWT).
    *   *Storage*: Supabase Storage (for uploaded files).
*   **Task Queue (Optional)**: **Celery + Redis**
    *   *Why?* Background processing for heavy document parsing tasks.

## ⚛️ Frontend (The User Experience)
*   **Framework**: **Next.js 14+ (App Router)**
    *   *Why?* Server-side rendering, API routes (BFF pattern), and industry standard for React apps.
*   **Language**: **TypeScript**
    *   *Why?* Type safety is critical for production-grade apps.
*   **Styling**: **Tailwind CSS**
    *   *Why?* Rapid UI development.
*   **Component Library**: **Shadcn/UI**
    *   *Why?* Beautiful, accessible, and customizable components that copy-paste into your code (no heavy npm dependency).
*   **State Management**: **TanStack Query (React Query)**
    *   *Why?* Best-in-class for handling server state (loading, error, caching).

## 🚀 Deployment Strategy (Production)
*   **Frontend**: **Vercel**
    *   *Why?* Native support for Next.js, Edge Network, and zero-config CI/CD. No manual Docker required here.
*   **Backend**: **Railway** or **Render** (Dockerized)
    *   *Why?* These PaaS platforms natively run **Docker Containers**. We build the image, they run it. It's much easier than managing raw AWS EC2 servers.
*   **Containerization**: **Docker**
    *   *Why?* We use Docker to *package* the backend so it runs exactly the same on your laptop as it does on Railway/Render.

## 🛠️ DevOps & Tools
*   **Linting/Formatting**: `ruff` (Python), `eslint` + `prettier` (JS/TS).
*   **Package Management**: `poetry` (Python), `npm`/`pnpm` (JS).
