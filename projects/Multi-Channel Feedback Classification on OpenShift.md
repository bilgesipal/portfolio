# 2- TextClassification TEB (REDHAT-OPENSHIFT)

## Attributes

| Attribute | Details |
|---|---|
| Version | last version |
| Date | 2023 |
| Prepared by | Bilge Şipal Sert (TEBArf) |
| Architecture Discussed with | TEB Architecture Team, Teb Arf Lead Architect, Presented in the new project Gate in TEB |
| Document Status | Accepted |
| Architecture Sharing | Solution architecture shared as PNG diagrams across several collaborative sessions |
| Project Scope | in PROD |
| Delivery Model | real-time processing (4sec) |

## Executive summary

Designed and deployed a multi-channel customer feedback classification system for TEB, covering ~20 input sources such as web, email, WhatsApp, mobile app, call center notes, and surveys.

Using a 4-level hierarchical taxonomy (**Group → Category → Topic → Detail**), I built a Hierarchical Classifier (**HiClass with XGBoost**) to replace the legacy BERT-based approach.

The system achieved **~85% multilabel accuracy**, significantly higher than the existing BERT system, and delivered **~10× faster inference on CPU**, enabling cost-efficient on-prem deployment.

The production architecture was implemented as fully containerized microservices on **Red Hat OpenShift** (on-prem, CPU), secured by **F5** and **CyberArk Conjur**, with near-real-time classification and routing.

This improved operational efficiency by reducing manual work in feedback processing.

## Modelling Pipeline (Training Phase)

- **Input Sources:** Textual customer feedback collected from ~20 different channels:
  - Web forms
  - Email
  - WhatsApp
  - Mobile App
  - Call Center notes
  - Surveys
  - etc.

- **Taxonomy:** 4-level hierarchical classification:
  - **Group** (5 main classes):
    - Şikayet (Complaint)
    - İhbar (Report/Notification)
    - Talep (Request)
    - Takdir–Teşekkür (Appreciation/Thanks)
    - Diğer (Other)
  - **Category** (~20 per group), e.g.:
    - ATM
    - Credit Card
    - Loans
    - Mobile Banking
    - Branch Service
    - Internet Banking
  - **Topic** (~20 per category)
  - **Detail** (up to 100 per topic) for granular issue/feedback classification

- **Model:** Hierarchical Classifier (**HiClass with XGBoost**)

- **Performance** (compared with the existing BERT-based system):
  - **~85% multilabel accuracy**
  - **~10× faster on CPU environments**, enabling efficient on-prem deployment

## Inference Pipeline (Production Phase)

**Architecture:** Fully containerized microservice-based architecture deployed on **Red Hat OpenShift** (on-prem, CPU-based).

## Workflow

### 1. Ingress Layer
- Multi-channel feedback routed via **IRIS Bus + Oracle IRIS DB**
- Entering the OpenShift cluster through secure ingress

### 2. Preprocessing Service
- Cleans, normalizes, and enriches incoming feedback
- Stores intermediate artifacts in **Object Store**

### 3. Classification Models
- **Primary Model (Call Center Model):** Hierarchical XGBoost classifier
- **Fallback Model** (trained with lower sampled data): Smaller model

### 4. Control & Governance
- **CoCI Service:** Coordinates inference workflow
- **Logging Service:** Captures detailed logs and audit trails
- **Secrets Management:** **CyberArk Conjur** for credentials/config

### 5. Security & Networking
- **F5** security protecting ingress/egress endpoints
- **Istio** service mesh for observability, routing, and resilience

### 6. Data & Reporting
- **PostgreSQL** for structured classification results
- **Elastic + Kibana** for search & analytics
- **Grafana + Prometheus** for operational monitoring
- **Model Reporting Dashboard** for observation

## Solution Architecture Overview

The MVP demonstrates that TEB Bank can run intelligent multi-channel customer feedback classification with real-time visibility, cost efficiency, and audit compliance.

- Feedback flows from **20+ channels** are unified and classified automatically
- The hierarchical model ensures both broad categorization (complaints, thanks, reports) and granular insights (**category → topic → detail**)
- Architecture enforces security and compliance via **F5** and **Conjur**
- Business teams gain faster customer insight loops and reduced manual workload

[Architecture Diagram](../assets/cocl.png)


## Key Business Outcomes

- Process daily volumes of customer feedback within **minutes instead of hours**
- Reduce manual tagging/review effort while maintaining accuracy
- Provide granular, structured feedback insights
- Deliver a full audit trail for banking compliance and governance

## Infrastructure Foundation

- **Platform:** Red Hat OpenShift (on-prem, CPU only)
- **Deployment:** Fully Dockerized microservice architecture
- **Security:** F5 gateways + Conjur for secrets management
- **Observability:** Elastic, Kibana, Grafana, Prometheus, Istio mesh
- **Data Persistence:** PostgreSQL, Object Store, Oracle IRIS DB integration