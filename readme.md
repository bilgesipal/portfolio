# Bilge Şipal Sert, PhD  
Applied AI Scientist | AI Systems Architect | NLP, LLM, Graph & Agentic AI

I design and deliver production-oriented AI systems that combine research depth with practical system building. My work spans NLP, LLMs, retrieval-augmented generation, graph-oriented reasoning, agentic AI, speech systems, and scalable AI architectures across banking, telecom, travel, insurance, and enterprise AI platform settings.

This portfolio highlights selected projects where I contributed as a researcher, technical lead, architect, and hands-on builder.

## Focus Areas

- Natural Language Processing (NLP)
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Graph-based learning and orchestration
- Agentic AI systems
- Speech-to-text and conversational AI
- AI architecture and production deployment
- Applied machine learning for enterprise systems
- AI governance-aware platform design

## Selected Delivery Projects

### 1. Afiniti — NLP for Contact Center Data
Worked on a patent-linked NLP pipeline for noisy contact-center transcripts. 
The solution combined TF-IDF n-grams, Word2Vec, and XGBoost-based multi-stage classification to improve transcript 
labeling and downstream next-best-action decisioning under noisy ASR conditions. 
The approach outperformed BERT and ByT5 baselines in this setting and contributed to a patent-related workstream and conference publication. 


**Highlights**
- Noisy ASR transcript labeling
- Multi-label classification pipeline
- Classical ML outperforming neural baselines in noisy settings
- Patent-linked research contribution

Project details: [NLP for Contact Center Data](./projects/nlp_for_contact_center_data.md)

---

### 2. TEB — Multi-Channel Feedback Classification on OpenShift
Designed and deployed a hierarchical customer feedback classification system for approximately 20 channels including web, email,
WhatsApp, mobile app, call center notes, and surveys. The solution used a hierarchical 
XGBoost-based classifier and achieved around 85% multilabel accuracy while being about 
10x faster than the legacy BERT-based system on CPU, enabling efficient on-prem deployment on Red Hat OpenShift. 

**Highlights**
- 20+ input channels
- Hierarchical classification taxonomy
- Real-time microservice architecture
- Red Hat OpenShift deployment
- Strong accuracy and CPU efficiency gains

Project details: [Multi-Channel Feedback Classification on Openshift ](projects/multi-channel_feedback_classification_on_openShift.md)

---

### 3. TEB — Secure RAG Q&A Platform
Designed a Retrieval-Augmented Generation platform on OpenShift AI for secure internal document question-answering. 
The platform integrated OCR, preprocessing, BERT-based embeddings, Qdrant vector search, Mistral-based generation,
KServe deployment, observability, and auditability. The architecture was designed for compliance, scalability, and controlled enterprise access. 


**Highlights**
- OCR + embeddings + vector search + generation
- BERT fine-tuning and Mistral integration
- Qdrant, KServe, OpenShift AI
- Secure and auditable enterprise RAG design
Project details: [Secure RAG Q&A Platform](projects/secure_rag_qa_platform.md)

---

### 4. TEB — IVR Speech-to-Text Modernization on Red Hat OpenShift
Led a proof-of-concept to evaluate and deploy an alternative IVR speech-to-text pipeline for TEB on Red Hat OpenShift.  
The work included benchmarking Whisper and GGML variants, fine-tuning Whisper-small on IVR-specific data, and designing a containerized inference service with FFmpeg-based audio preprocessing and asynchronous transcription.  
The solution was built for near real-time processing on on-prem OpenShift, with support for CPU/GPU deployment and downstream integration into TEB’s NLP classification workflows.  

**Highlights**
- Benchmarking of Whisper (small, base, large) and GGML models
- Fine-tuned Whisper-small on IVR-domain data
- FFmpeg preprocessing + Torch-based model serving
- Async inference pipeline for improved throughput
- Dockerized deployment on Red Hat OpenShift
- Designed as a candidate replacement for the existing 3rd vendor STT system

Project details: [IVR Speech-to-Text Modernization on Red Hat OpenShift](./projects/stt_for_ivr_openshift.md)

---

### 5.  GraphMata — Multi-Agent Travel AI Platform (for BIZIGO)
Led the AI transformation of a B2B travel platform into an event-driven multi-agent orchestration system. 
The platform introduced LLM and reflex-agent-based orchestration, 
policy-aware automation, multi-channel interaction, and personalization on GCP/GKE.
The system supported corporate travel workflows across chat, messaging, and email, and contributed to TÜBİTAK-funded work. 


**Highlights**
- Multi-agent orchestration
- Event-driven architecture
- GCP / Kubernetes deployment
- Personalized and policy-aware travel workflows
- Scientific and technical leadership

Project details:  [GraphMata — Multi-Agent Travel AI Platform](./projects/multi-agent_travel_ai_platform.md)

---

### 6. Insurance Claims Agentic AI MVP (for NN)
Designed an agentic AI claims evaluation architecture on Databricks/Azure for Romanian insurance operations. 
The MVP focused on auditability, private networking, document intelligence, vector search, multi-agent orchestration,
and regulatory alignment. The solution targeted faster claim processing, reduced manual work, and better traceability. 

**Highlights**
- Databricks-native architecture
- Multi-agent claim evaluation pipeline
- Vector search and document intelligence
- Audit trail and regulatory compliance
- Near real-time claims processing

[Project details](./projects/claims-agentic-ai.md)

---

### 7. IT Issue Resolver Module (for Getir)
Designed an AI-based IT support module integrated into an existing agentic assistant ecosystem on AWS. 
The system combined intent detection, slot filling, RAG over Confluence content, Redis-based session memory, 
MongoDB archival, and automated Jira/MCP ticket creation for unresolved issues.


**Highlights**
- Intent classification and slot filling
- RAG for technical support workflows
- Jira/MCP ticket creation
- AWS-based integration architecture
- Agentic assistant interoperability

[Project details](./projects/getir-it-agent.md)

## Selected Architecture & Platform Design Work

### 8. Turkish Technology — Advanced AI Platform Reference Architecture
Authored a reference architecture for enterprise-scale Generative AI and Agentic AI systems. 
The architecture defines a layered platform including Interaction, AI Gateway, Orchestration, 
Model Hub, MCP/Tool layer, DocAI/RAG, Governance & Security, Monitoring, and Infrastructure. 
It emphasizes policy enforcement, auditability, model lifecycle control, controlled tool access, 
and the separation of governance definition from enforcement across Gateway, Orchestration, Model Hub, and DocAI. 


**Highlights**
- AI Gateway + Orchestration + Model Hub + DocAI control-plane design
- Governance-aware GenAI and agentic AI architecture
- Zero-trust tool integration and MCP standardization
- Prompt lineage, auditability, policy enforcement, and model risk control
- Enterprise platform design for secure and scalable AI adoption



---

### 9. Turkish Technology — Machine Learning Platform Reference Architecture
Authored a reference architecture for enterprise machine learning systems covering the full ML lifecycle:
data, feature engineering, model development, deployment, observability, governance, and DevSecOps/GitOps. 
The design includes OpenShift AI, GPU/CPU separation, 
feature store, model registry, explainability, retraining pipelines, monitoring, and security controls for regulated environments. 

**Highlights**
- End-to-end enterprise ML lifecycle architecture
- Feature store, model registry, model card, and retraining design
- Monitoring for drift, latency, and accuracy decay
- Governance, explainability, and regulated-environment controls
- DevSecOps and GitOps alignment for ML delivery

---

### 10. FIYUU — ORDER BATCHING & COURIER

 #### OPERATIONS OPTIMIZATION
**Role:** Senior AI Engineer, GiniTalent — contracted to fiyuu (ATA Express)
**Project Scope:** Operations research, simulation, and parameter optimization

**Executive Summary**
As fiyuu’s first and only AI engineer, I designed and implemented a decision-support framework to evaluate
how restaurant orders can be grouped into delivery packages while balancing courier availability and
customer delivery times. I translated operational rules into an event-driven simulation, optimized hub-specific
parameters, and developed a Mixed-Integer Linear Programming (MILP) benchmark. The study covered
39,637 delivered orders across 12 hubs, with separate periods for parameter selection and validation.

**Problem & Motivation**

Order batching depends on geographic proximity, restaurant preparation times, order arrival patterns, courier
availability, and delivery constraints. The objective was to distinguish opportunities achievable through
configuration changes from limitations associated with demand patterns, operational constraints, and
sequential assignment decisions.

**Solution Overview**
 **1. Operational Data Pipeline:** Built a Python and PostgreSQL pipeline combining orders, delivery estimates,
courier assignments, package records, and hub capacity events. Produced a validated order-level dataset
with 61 fields, with join-cardinality checks, duplicate detection, and consistent timezone handling.

**2. Event-Driven Simulation:** Developed a simulator that processes orders chronologically, maintains open
packages, assigns couriers, and calculates pickup and delivery routes. Modelled restaurant proximity,
customer hexagons, route corridors, preparation times, shifts, and conditional third-order eligibility. Applied a
40-minute order-to-delivery constraint when evaluating merges and measured subsequent violations.

**3. Hub Parameter Optimization:** Used Optuna GridSampler to evaluate 960 configurations per hub,
varying hexagon resolution, customer proximity radius, courier search distance, and restaurant pickup
distance. Evaluated delivery-time and assignment constraints, including a scenario separating shopping-mall
and non-mall restaurants.

**4. MILP Benchmarking:** Formulated order grouping as a set-partitioning problem using SciPy MILP and
HiGHS. Compared sequential simulation with a retrospective optimization benchmark, recorded solver gaps,
and verified that every order belonged to exactly one selected package.

**Validation & Results**
Selected parameters on six days of operational data and evaluated frozen configurations on four subsequent
days. Across 16,841 validation orders, simulated package count decreased from 10,502 to 9,788: 714
fewer packages (6.8%). Orders per package increased from 1.604 to 1.721 (7.3%). Three hubs accounted
for approximately 90% of the simulated package reduction. Results are offline improvements against the
existing-configuration model baseline; production savings require operational validation.

**Role & Contribution**
Owned problem formulation, SQL extraction, simulation development, parameter search, MILP modelling,
and technical documentation. Produced hub-level recommendations showing batching gains, customer
delivery-time trade-offs, and priorities for controlled operational pilots.
Technology: Python · PostgreSQL · pandas · NumPy · Shapely · Optuna · SciPy · HiGHS · Jupyter






## Research, Publications & Patent

My research spans mathematics, machine learning, NLP, and graph-based learning, with publications in areas such as word sense disambiguation, 
semantic diffusion, text classification, and few-shot learning. I have published journal and conference work, 
completed graduate research in mathematics, and contributed to patent-linked industrial NLP innovation.

**Selected publications**
- *Enhancing the performance of WSD task using regularized GNNs with semantic diffusion* — IEEE Access, 2023 
- *Hyperbolic centroid calculations for text classification* — arXiv, 2022 
- *Word sense disambiguation using semantic kernels with class-based term values* — Turkish Journal of Electrical Engineering and Computer Sciences, 2019 
- *A multi-label few-shot learning with combinations of layers* — Intelligent Systems Conference, 2023

**Graduate research**
- PhD, *Border basis schemes* — Universität Passau, 2017 
- Master’s, *Gröbner bases and some applications* — Koç University, 2007 

**Patent**
- *Natural language processing with contact center data* — WO2024020171A2, 2024 
## Full Portfolio

[Download full portfolio PDF](./portfolio.pdf)

## Tech Stack

**Languages & Frameworks**  
Python, FastAPI, PyTorch, LangGraph, LangChain

**LLM / NLP / AI**  
OpenAI, Mistral, Whisper, BERT, RAG, vector search, hierarchical classification, agentic workflows

**Infra / Platforms**  
Red Hat OpenShift, OpenShift AI, GCP/GKE, AWS, Azure Databricks, KServe, Docker, Kubernetes

**Data / Storage / Search**  
Qdrant, PostgreSQL, Redis, MySQL, MongoDB, Delta Lake, Unity Catalog, PgVector

**Observability / Security / Ops**  
Grafana, Prometheus, Kibana, Istio, CyberArk Conjur, private endpoints, audit-focused AI design

## What I Build

I am most interested in roles and collaborations at the intersection of:

- applied AI research
- production-grade AI systems
- language and knowledge systems
- graph and retrieval-based intelligence
- agentic orchestration
- decision-support and enterprise AI
- AI platform and reference architecture design

## Contact

- LinkedIn: [linkedin.com/in/bilge-sipal-sert-phd-5807a1158](https://www.linkedin.com/in/bilge-sipal-sert-phd-5807a1158)
- GitHub: [github.com/bilgesipal](https://github.com/bilgesipal)

---

*Note: Some code and internal implementation details are not public due to enterprise confidentiality. 
Please reach out if you would like to discuss specific technical contributions in more detail.*
