# Project Planning: NexusAI (Enterprise Knowledge Hub)

## Overview
NexusAI is a production-grade RAG (Retrieval-Augmented Generation) application designed to allow users to upload documents (PDF, TXT, MD) and chat with them using advanced LLMs. This project serves as a practical implementation to learn OpenAI API, Vector Databases, and modern web development patterns.

## 🚀 Roadmap

### Phase 1: Foundation & Setup (Current Focus)
- [ ] Initialize Monorepo structure.
- [ ] Setup Python FastAPI backend environment.
- [ ] Setup Next.js Frontend environment.
- [ ] Configure Docker Compose for local development (DBs).

### Phase 2: Backend Core (The Brain)
- [ ] **API Architecture**: Setup FastAPI with Router, Dependency Injection.
- [ ] **Auth Middleware**: Verify Supabase JWT tokens in FastAPI (Security).
- [ ] **Ingestion Endpoint**: Create `POST /upload` endpoint (Backend acts as Gateway).
- [ ] **Storage Logic**: Backend uploads validated files to Supabase Storage.
- [ ] **Embedding Service**: Use OpenAI `text-embedding-3-small` -> Store in `pgvector`.

### Phase 3: Frontend Core (The Face)
- [ ] **UI Library**: Setup Tailwind CSS and Shadcn/UI.
- [ ] **Chat Interface**: Build a ChatGPT-like UI with streaming support.
- [ ] **Document Manager**: Dashboard to view/delete uploaded files.
- [ ] **State Management**: React Query / Zustand for API state.

### Phase 4: Intelligence (LangGraph Agent)
- [ ] **State Design**: Define the `AgentState` (TypedDict) to hold messages and context.
- [ ] **Node Implementation**:
    - `retrieve`: Fetch relevant chunks from Supabase.
    - `grade`: LLM checks if the retrieved chunks are relevant.
    - `generate`: LLM answers the question.
- [ ] **Graph Construction**: Connect nodes with conditional edges (e.g., if "grade" is fail -> loop back to "retrieve").
- [ ] **Streaming**: Stream the graph events to the frontend.

### Phase 5: Production Readiness
- [ ] **Authentication**: Integrate Supabase Auth on Frontend & Verify Tokens on Backend.
- [ ] **Rate Limiting**: Prevent API abuse.
- [ ] **Testing**: Pytest for backend, Jest/Playwright for frontend.
- [ ] **Deployment**: Dockerfile creation and CI/CD basics.

## 🧠 Learning Goals
1.  **OpenAI API**: Assistants API vs. Chat Completions API.
2.  **Vector Search**: Understanding embeddings and cosine similarity.
3.  **Modern Python**: Async/Await, Type hinting, Pydantic validation.
4.  **System Design**: Decoupling ingestion from query services.
