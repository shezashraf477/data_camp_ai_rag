# 🎓 Learning Goals & Workflow

## 🚀 What You Will Master
By building NexusAI, you are bridging the gap from "Software Engineer" to "AI Engineer".

### 1. **AI Engineering & LLMs**
*   **RAG (Retrieval-Augmented Generation)**: How to feed private data to an LLM without fine-tuning.
*   **Vector Databases**: Understanding Embeddings (semantic meaning) vs. Keyword search. Using `pgvector` in Production.
*   **LangGraph (Agentic Workflow)**: Moving beyond linear chains to build **Stateful Agents** with loops (Cycles) and decision-making capabilities.
*   **Prompt Engineering**: Structuring system prompts to control AI behavior.

### 2. **Backend Architecture (Python/FastAPI)**
*   **Clean Architecture**: separating `API` (Routes) from `Services` (Logic) and `Core` (Config).
*   **Async Python**: Managing concurrent OpenAI and Database calls efficiently.
*   **Pydantic**: Runtime data validation (crucial for LLM outputs).

### 3. **Full-Stack Integration (Next.js)**
*   **Next.js 14 App Router**: Server Components vs. Client Components.
*   **Streaming UI**: How to stream text token-by-token from the backend to the frontend (like ChatGPT).

### 4. **Infrastructure & DevOps**
*   **Supabase**: Managing Auth, Database, and Storage in one platform.
*   **Docker**: Containerizing a Python application for consistent deployment.

---

## 🔄 The Workflow Diagrams

### 1. **Ingestion Workflow** (Teaching the AI)
This is what happens when a user uploads a PDF.

```mermaid
graph LR
    User[👤 User] -->|Uploads PDF| FE[⚛️ Frontend]
    FE -->|File + Token| API[🐍 Backend API]
    
    subgraph "Backend Processing"
        API -->|Auth Check| Auth[🛡️ Supabase Auth]
        API -->|1. Save File| Storage[📦 Supabase Storage]
        API -->|2. Extract Text| Parser[📄 PDF Parser]
        Parser -->|3. Create Embeddings| OpenAI[🧠 OpenAI API]
        OpenAI -->|Vectors| DB[(🗄️ Supabase pgvector)]
    end
```

### 2. **Chat Workflow** (The LangGraph Agent)
This is the "Thinking" process when a user asks a question.

```mermaid
graph TD
    User[👤 User] -->|Question| API[🐍 Backend API]
    API -->|Start Agent| Agent[🤖 LangGraph Agent]
    
    subgraph "LangGraph Cycle (The Brain)"
        Agent --> Retrieve[🔍 Node: Retrieve Docs]
        Retrieve -->|Fetch Chunks| DB[(🗄️ Supabase pgvector)]
        Retrieve --> Grade[⚖️ Node: Grade Relevance]
        
        Grade -->|Is Relevant?| Decision{Decision}
        
        Decision -- Yes --> Generate[✍️ Node: Generate Answer]
        Decision -- No --> Rewrite[🔄 Node: Rewrite Query]
        
        Rewrite -->|New Query| Retrieve
    end
    
    Generate -->|Stream Answer| User
```
