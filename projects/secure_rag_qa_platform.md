# 4- RAG TEB (OpenShift AI)

## Attributes

| Attribute | Details |
|---|---|
| Version | last version |
| Date | 2024 |
| Prepared by | Bilge Şipal Sert (TEBArf) |
| Architecture Discussed with | TEB Architecture Team |
| Document Status | Accepted |
| Architecture Sharing | Solution architecture shared as PNG diagrams across several collaborative sessions |
| Project Scope | in PoC |
| Delivery Model | near real-time processing (5sec) |

## Executive Summary

The TEB RAG Q&A Bot platform leverages Retrieval-Augmented Generation (RAG) deployed on Red Hat OpenShift AI to provide secure, scalable, and auditable access to internal TEB documents.

The system integrates OCR, preprocessing, embedding generation (BERT), semantic retrieval (Qdrant), and generative AI models (Mistral) to create a robust Q&A solution.

The architecture ensures:
- **Compliance & Auditability** via PostgreSQL and delta storage
- **Scalability & Flexibility** via serverless deployment with KServe and AI-HUB
- **Observability** via Grafana and Prometheus monitoring
- **Security & Access Control** via TEB security keys and a RAG proxy

## Architecture Overview

The platform is split into **Training** and **Production** environments within OpenShift AI.

![Architetcure](..//assets/rag.png)

### Training Environment
- Fine-tuning of **BERT** and **Mistral** models
- Managed via **AI-HUB** and **Jupyter notebooks**
- Outputs stored in **Object Store** and **PostgreSQL** for model deltas and metadata

### Production Environment (RAG Namespace)
- **OCR + preprocessing** of TEB documents
- **BERT-CAIKIT** for embedding generation
- **Qdrant** as a vector database for semantic search
- **Mistral** served via **KServe** for natural language generation
- **AI-HUB** for serverless deployment management
- **RAG Service** to orchestrate retrieval + generation
- **Istio** for service mesh and routing
- **Grafana & Prometheus** for system monitoring

### Frontend & Access Layer
- User Admin accesses the platform through a **React frontend**
- Requests flow through a **RAG Proxy** secured with **TEB security keys**
- The proxy communicates with the **RAG Application Service**
- The application integrates with **PostgreSQL** for structured storage and auditability

## Key Components

- **BERT FineTune** → custom embeddings for domain-specific retrieval
- **Mistral FineTune** → generative LLM fine-tuned for TEB-specific Q&A
- **OCR Service** → text extraction from scanned documents
- **Qdrant** → vector database for semantic retrieval
- **RAG Service** → core orchestrator connecting retrieval and generation
- **Grafana & Prometheus** → observability and monitoring
- **AI-HUB** → model lifecycle and deployment management
- **PostgreSQL** → metadata and deltas for audit and compliance
- **Istio** → service mesh for routing and scalability

## Solution Architecture Summary

The platform was designed as an enterprise RAG system for secure internal document question-answering in a banking environment.

It combines:
- document ingestion and OCR
- preprocessing and embedding generation
- semantic retrieval over enterprise knowledge
- controlled LLM-based answer generation
- secure proxy-based access
- observability, auditability, and scalable model serving

This design supports compliance-sensitive usage while keeping 
the system modular and production-oriented.

## Benefits

- **Compliance Ready**: audit trail of sources
- **Scalable & Resilient**: OpenShift AI with serverless KServe
- **Secure**: proxy-controlled access with TEB security keys
- **Future-Proof**: supports multi-model orchestration via AI-HUB

## Next Steps

- Finalize fine-tuning of **BERT** and **Mistral** models
- Deploy the **RAG Service** in the production namespace
- Conduct pilot testing with selected TEB documents
- Integrate observability dashboards for KPIs such as latency, accuracy, and usage
- Complete security and compliance validation with the TEB InfoSec team

## Portfolio-Style Summary

Designed a secure enterprise RAG platform 
on **Red Hat OpenShift AI** for internal TEB document Q&A.

The solution separated training and production environments, 
integrating **OCR**, **BERT-based embeddings**, 
**Qdrant vector search**, **Mistral generation**, 
**KServe serverless deployment**, and **proxy-controlled access** into a 
scalable and auditable architecture.

### Highlights
- OCR + preprocessing + retrieval + generation pipeline
- BERT and Mistral fine-tuning
- Qdrant semantic search
- KServe + AI-HUB deployment model
- PostgreSQL-backed auditability
- Grafana, Prometheus, and Istio-based observability and routing
- Security-focused enterprise access design