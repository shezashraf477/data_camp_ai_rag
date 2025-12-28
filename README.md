# NexusAI: Intelligent Document Insight Platform

**NexusAI** is a production-grade full-stack application that demonstrates how to build a modern RAG (Retrieval-Augmented Generation) system. It allows users to upload their own data and ask questions about it, leveraging the power of LLMs like OpenAI's GPT-4.

## 📂 Project Structure

```bash
.
├── backend/            # Python FastAPI application
│   ├── app/            # Application logic
│   ├── tests/          # Pytest suite
│   ├── pyproject.toml  # Python dependencies
│   └── Dockerfile
├── frontend/           # Next.js application
│   ├── src/            # React components and pages
│   ├── package.json    # Node dependencies
│   └── Dockerfile
├── PLANNING.md         # Roadmap and feature tracking
├── TECH_STACK.md       # Architectural decisions
└── docker-compose.yml  # Local development orchestration
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Python 3.11+
- Docker Desktop (optional but recommended)
- OpenAI API Key

### Quick Start (Plan)

1.  **Backend Setup**:
    ```bash
    cd backend
    pip install poetry
    poetry install
    poetry run uvicorn app.main:app --reload
    ```

2.  **Frontend Setup**:
    ```bash
    cd frontend
    npm install
    npm run dev
    ```

## 📚 Documentation
- [Planning & Roadmap](./PLANNING.md)
- [Tech Stack & Architecture](./TECH_STACK.md)
