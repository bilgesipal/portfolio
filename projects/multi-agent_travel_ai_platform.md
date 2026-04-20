# 5- Bizigo / GraphMata — Multi-Agent Travel AI Platform (GCP-GKE)

## Attributes

| Attribute | Details |
|---|---|
| Version | v1.0 |
| Date | 2025 |
| Prepared by | Bilge Şipal Sert — Prometa Lead AI Engineer & Scientific Project Leader |
| Reviewed by | Prometa AI & Bizigo Consortium (TÜBİTAK Joint Funding Applications) |

## Solution Architecture Overview

Bizigo, originally a B2B travel planner for corporate reservations such as hotel, flight, and car rental, was transformed into **GraphMata**, an event-based multi-agent AI orchestration system.

The platform enables multichannel travel management across chatbots, email, and messaging, with policy-driven automation, personalization, and compliance controls.

GraphMata introduces:
- **Multi-agent orchestration** using LLM-based and reflex-style agents
- **Event-driven architecture** on GCP with Redis and Pub/Sub backbone
- **AI personalization layers** for corporate travel optimization
- **Integrated reporting dashboards** for spend, compliance, and sustainability

This transformation underpinned two TÜBİTAK-funded projects with Bizigo and Prometa, where the role evolved from initial developer to Technical Lead and then Scientific Leader.

## Infrastructure

### Compute
- GCP AI services with containerized microservices on Kubernetes
- AI agents deployed as independent services

**Outcome:** Scalable compute for NLP and LLM workloads with elastic resource usage.

### Networking
- Private endpoints for APIs such as travel suppliers, payment systems, and Google Places
- Pub/Sub-based event routing with no public IP exposure

**Outcome:** Secure, policy-compliant event distribution.

### Storage
- MySQL for structured business data such as reservations, policies, and users
- Redis cluster for session state and conversational memory

**Outcome:** High-throughput, low-latency data handling.

## Architecture Summary

The architecture organizes Bizigo’s transformation into a modern AI platform with clear layers for:
- user-facing applications
- API and gateway control
- event-driven orchestration
- LLM and speech tooling
- supplier integrations
- policy and compliance logic
- observability and admin visibility

The system is designed to support both online and offline interaction channels while keeping orchestration deterministic, traceable, and scalable.

## Solution Components — From Apps to Orchestration

| Layer | Key Services | Why It Matters |
|---|---|---|
| Experience | Bizigo Apps (web, chatbot, messaging, email) | Seamless user entry points across online and offline channels |
| Ingress & API Fabric | API Gateway, policy filters | Protects backend from misuse; enforces JWT, rate limits, and AI guardrails |
| Agent Runtime | AI Orchestrator Agent, Simple Reflex Agents, Goal-Based Agents | Deterministic orchestration of booking flows with audit-friendly replay |
| LLM & Tooling | OpenAI / Custom LLM, Coqui TTS, Whisper ASR | Conversational AI with speech support; fallback models improve resilience |
| Travel Services | Hotel, Flight, Car APIs, Google Places | Unified supplier orchestration with personalization |
| Data & Policy Engine | Company parameters, approval workflows | Ensures compliance with budget, limits, and multi-step approvals |
| Observability & Logs | Log Service, Connect Service, Admin Panel | Provides operational visibility, FinOps tracking, and policy monitoring |
| Security & Governance | KVKK / GDPR compliance, secrets rotation | Supports data minimization, encrypted communication, and legal compliance |

## Core Architectural Characteristics

![Architecture](..//assets/agentic_system_gcp.png)

- **Multi-agent orchestration:** modular agents coordinate travel flows and domain-specific actions
- **Event-driven design:** Pub/Sub and Redis enable scalable asynchronous coordination
- **Multichannel support:** web, chatbot, messaging, email, and offline processing flows
- **Policy-driven travel automation:** company rules and approvals are embedded into orchestration
- **Speech-enabled interaction:** Whisper ASR and Coqui TTS support voice scenarios
- **Admin and operations visibility:** dashboards and services support monitoring and oversight
- **Compliance-aware platform design:** privacy, governance, and secure integration are built in

## Business and Technical Value

- Converts a traditional B2B travel planner into an AI-first orchestration platform
- Improves personalization in travel search and booking assistance
- Supports secure enterprise travel workflows with approval and policy control
- Expands interaction beyond standard web UX into conversational and offline channels
- Enables observability for compliance, spend management, and sustainability reporting
- Provides a scalable foundation for future agent-based travel operations

## Portfolio-Style Summary

Designed the transformation of Bizigo from a traditional B2B travel planner into **GraphMata**, a multi-agent AI travel orchestration platform on **GCP/GKE**.

The solution combined event-driven architecture, independent AI agents, Redis-based conversational state, Pub/Sub coordination, multichannel user interaction, policy-aware automation, and enterprise reporting into a scalable travel AI platform.

### Highlights
- Multi-agent orchestration for travel workflows
- Event-driven architecture on GCP with Redis and Pub/Sub
- Kubernetes-based containerized AI services
- Multichannel travel support across chatbot, email, messaging, and apps
- Policy, approval, and compliance-aware orchestration
- Whisper ASR and Coqui TTS integration for speech-enabled interaction
- Admin, logging, and reporting layers for operational visibility

## Summary

This project demonstrates how Bizigo’s traditional B2B travel planner was transformed into an AI-first corporate travel orchestration platform through GraphMata.

It highlights:
- the multi-agent AI architecture
- the integration of personalization and compliance layers
- the event-driven GCP foundation
- the leadership role across architecture, delivery, and scientific direction