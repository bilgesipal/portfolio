# AtexPro for Afiniti

**Title:** Natural Language Processing with Contact Center Data (WO2024020171A2)  
**Accounts:** AT&T and Bouygues - AFINITI  
**Publication Date:** 25 Jan 2024  
**Done:** 2020-2023

## My Reference Work

- **PCT (Patent) International Publication (A2):**  
  WO2024020171A2 — *Natural Language Processing with Contact Center Data*
- **Conference Paper:**  
  Sert, B., Aydın, C. R., Younus, A. (2023).  
  *A multi-label few-shot learning with combinations of layers.*  
  In *Intelligent Systems Conference* (pp. 792–806). Springer Nature Switzerland Cham.

## Executive Summary

This invention introduces a practical NLP pipeline that automatically labels noisy contact-center transcripts and uses those labels to train a behavioral pairing model.

The pairing model helps recommend which action/offer an agent should propose next during a call/chat, 
explicitly learning from both accepted and not-accepted actions within historical conversations.

The system favors robust classical feature engineering, such as TF-IDF n-grams and Word2Vec, 
with gradient-boosted trees over noise-sensitive end-to-end neural baselines when ASR noise is high.

**Outcome:** Improved transcript labeling quality and downstream action/offer decisioning compared 
to fine- tuned BERT/ByT5 baselines under noisy ASR conditions.

## Problem & Motivation

- Contact centers must decide which action/offer to present, but ASR transcripts are noisy, and historic labels typically exist only for accepted actions.
- Prior systems ignore proposed but not accepted actions, producing biased pairing models.
- A labeling and representation pipeline is needed that is resilient to transcription errors, can surface all action mentions, and can feed a decisioning model.

## Solution Overview

The core idea is to build a multi-level feature extraction and labeling pipeline over transcripts, then train a coarse-to-granular classifier stack, such as XGBoost,
to produce reliable action labels.

These labels are then used to construct or update a pairing model for next-best-action recommendation.

## Key Components

### 1. Transcript Labeling Pipeline

- Multi-level features: TF-IDF word n-grams (1–3), context vectors such as Word2Vec, and optional domain lexicons
- Coarse classifier to granular classifier cascade
- Handling of both accepted and not-accepted action mentions

### 2. Vectorization / Representation

- Weighted combination of intermediate vectors to form a robust transcript embedding for classical ML

### 3. Behavioral Pairing Model

- Learns agent-contact type-action probabilities from labeled transcripts
- Deployed to recommend next-best action/offer during live routing and assistance


![AtexPro for Afiniti Architecture](assets/AtexPro%20for%20Afiniti.jpg)

## Methods & Techniques

- Noise-robust features: TF-IDF (1–3 n-grams, approximately 70k features) plus Word2Vec context vectors
- Modeling: Gradient-boosted trees (XGBoost) for both coarse and fine action classes
- Training: Supervised learning on labeled transcripts, including labels for proposed actions that were not accepted to mitigate acceptance bias
- Inference: Label current transcript segments, compute action probabilities, and feed results to real-time agent assist

## Results

- On two noisy ASR datasets (A and B), the TF-IDF + Word2Vec + XGBoost approach outperformed the BERT and ByT5 baselines for both single-label and multi-label prediction
- Gains are attributed to the robustness of engineered features to ASR errors and domain-specific noise

## Novelty & Claims

- Incorporates not-accepted action mentions as a signal for training pairing models
- Multi-level feature extractor with explicit weighting to form a single transcript vector
- Two-stage coarse-to-granular labeling architecture tailored for contact-center actions
- Application of these labeled signals to a behavioral pairing and next-best-action recommender

## Implementation Notes

- **Data:** Historical contact-center transcripts; ASR-engine agnostic; language support via stopword lists and embeddings
- **Serving:** Real-time API feeding agent-assist UI or routing engine
- **MLOps:** Periodic retraining as new offers/actions roll out, with drift monitoring on ASR quality and class distribution

## Role & RAC

- **Research & Prototyping:** Lead (problem framing, pipeline design, baselines)
- **Data Engineering:** Shared (transcript pipelines, labeling QA)
- **Model Training & Evaluation:** Lead (feature extraction, XGBoost stack, benchmarks)
- **Patent Drafting / Review:** Shared with counsel
- **Productization (Pairing API):** Shared with the DevOps team

## Impact

- Faster, more relevant agent offers and reduced handle time
- Better utilization of scarce offers/actions through improved pairing
- Maintains performance under high transcription noise