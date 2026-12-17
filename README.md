AI Business Management Platform — V20.1

An AI-powered business management platform combining RAG, tool calling, backend-controlled authorization, and deterministic business logic.

V20.1 is an independent engineering project exploring how Large Language Models can interact with business systems through controlled backend workflows, structured data access, and context-aware retrieval.

The platform integrates AI capabilities with conventional backend engineering to support business operations while keeping critical data access and computation under application control.

Architecture & Engineering Highlights

1. Backend-Controlled AI Tool Calling

- LLMs can identify and request available tools based on user intent.
- Tool execution is handled by the backend rather than allowing direct database access by the model.
- Authorization and permission checks are handled within the application layer before protected operations are executed.
- Designed to support role-based and organization-scoped access patterns.

2. Deterministic Backend Computation

- Financial calculations, aggregations, and business-data processing are performed by backend logic.
- The LLM receives structured results and focuses on interpreting and presenting them.
- This reduces reliance on model-generated arithmetic and improves consistency in data-driven responses.

3. Retrieval-Augmented Generation (RAG)

- Document ingestion and text processing.
- Chunking and embedding generation.
- Semantic retrieval using a vector database.
- Retrieved context can be incorporated into AI workflows to answer questions about business documents and information.

4. Local LLM Integration

- Supports locally hosted language models through Ollama.
- Separates model interaction from core business logic.
- Explores privacy-conscious AI deployment by keeping model inference local.

5. Asynchronous Backend Workflows

- Background task processing with Celery.
- Redis-backed task infrastructure.
- Separate worker and scheduler services for asynchronous operations.

Technical Stack

Area| Technologies
Backend| Python, FastAPI
Database| PostgreSQL, SQLAlchemy
AI| LLM Integration, RAG, Tool Calling
Local Inference| Ollama
Vector Search| pgvector
Background Processing| Celery, Redis
Infrastructure| Docker, Docker Compose
Database Migrations| Alembic

Project Status & Source Code

V20.1 is an independent portfolio and engineering project. The complete source code is maintained separately.

This public repository serves as a technical overview of the project's architecture, engineering decisions, and technology stack.

A technical walkthrough and architecture discussion can be arranged upon request.
