AI Business Management Platform — V20.1

An AI-powered business management platform combining Retrieval-Augmented Generation (RAG), LLM tool calling, backend-controlled authorization, and deterministic business logic.

V20.1 is an independent engineering project exploring how Large Language Models can interact with business systems through controlled backend workflows, structured data access, and context-aware information retrieval.

The platform combines AI capabilities with conventional backend engineering to support business operations while keeping critical data access, authorization, and computation under application control.

---

Architecture & Engineering Highlights

1. Backend-Controlled AI Tool Calling

- LLMs can identify and request available tools based on user intent.
- Tool execution is managed by the backend rather than allowing direct database access by the model.
- Authorization and permission checks are handled within the application layer before protected operations are executed.
- Designed to support role-based and organization-scoped access patterns.

2. Deterministic Backend Computation

- Financial calculations, aggregations, and business-data processing are performed by backend logic.
- The LLM receives structured results and focuses on interpreting and presenting them.
- Reduces reliance on model-generated arithmetic and improves consistency in data-driven responses.

3. Retrieval-Augmented Generation (RAG)

- Document ingestion and text processing.
- Text chunking and embedding generation.
- Semantic retrieval using vector search.
- Retrieved context can be incorporated into AI workflows to answer questions about business documents and information.

4. Local LLM Integration

- Supports locally hosted language models through Ollama.
- Separates model interaction from core business logic.
- Explores privacy-conscious AI deployment through local model inference.

5. Asynchronous Backend Workflows

- Background task processing with Celery.
- Redis-backed task infrastructure.
- Separate worker and scheduler services for asynchronous operations.

---

Technical Stack

Backend Engineering

- Python
- FastAPI
- SQLAlchemy
- Alembic

Database & Data Management

- PostgreSQL
- pgvector
- SQL

AI & LLM Integration

- Retrieval-Augmented Generation (RAG)
- LLM Tool Calling
- Local LLM Integration
- Ollama
- Semantic Search

Asynchronous Processing

- Celery
- Redis

Infrastructure & Deployment

- Docker
- Docker Compose

---

Project Scope

V20.1 brings together several engineering concepts in one application:

- AI-assisted business operations.
- Structured business data access.
- Document-based question answering.
- Backend-managed business calculations.
- Role-based access control.
- Organization-scoped data access.
- Asynchronous background processing.

The project focuses on the integration of AI workflows with conventional backend systems, rather than treating an LLM as an isolated chatbot.

---

Project Status & Source Code

V20.1 is an independent portfolio and engineering project.

The complete source code is maintained in a separate private repository.

This public repository serves as a technical overview of the project's architecture, engineering decisions, and technology stack.

A technical walkthrough and architecture discussion can be arranged upon request.
