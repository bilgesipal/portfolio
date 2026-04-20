# 3- IVR TO REPLACE THE EXISTING 3RD VENDOR STT SYSTEM FOR TEB (REDHAT-OPENSHIFT)

## Attributes

| Attribute | Details |
|---|---|
| Version | last version |
| Date | 2024 |
| Prepared by | Bilge Şipal Sert (TEBArf) |
| Architecture Discussed with | TEB Architecture Team, Teb Arf Lead Architect |
| Document Status | Accepted |
| Architecture Sharing | Solution architecture shared as PNG diagrams across several collaborative sessions |
| Project Scope | in PoC |
| Delivery Model | near real-time processing (5sec) |

## 1) Benchmarking Phase

### Models Tested
- OpenAI Whisper (small, base, large)
- GGML quantized models (CPU-friendly)

### Observations

#### GGML models
- Faster initial load time
- Inference speed did not significantly improve vs CPU/GPU baselines

#### Whisper models
- GPU-based inference outperformed CPU and GGML for throughput
- Fine-tuned Whisper-small on IVR domain data delivered the best balance of speed and accuracy

## 2) Training Pipeline

- **Fine-tuning:** Whisper-small fine-tuned on IVR-specific data
- **Framework:** Hugging Face pipeline with GPU acceleration
- **Export:** Converted fine-tuned model to Torch format for production

## 3) Inference Pipeline (Deployed on OpenShift)

### Workflow
1. **Audio Input** → Raw IVR/call recordings
2. **FFmpeg** → Audio preprocessing (downsampling, format normalization)
3. **Torch Load (Whisper-small)** → Model served as PyTorch module
4. **Async Inference** → Transcription runs asynchronously for faster throughput
5. **Output** → Transcribed text fed into downstream NLP classification (multi-channel feedback system)

### Deployment
- Containerized microservice (Docker)
- Deployed to Red Hat OpenShift (on-prem, CPU+GPU nodes)
- Exposed as a single service API for transcription requests

## Planned Next Steps (Before Transition)

- Parallel inference line: Deploy the **existing 3rd vendor STT system** (via Genesys integration) alongside the Whisper pipeline
- Head-to-head comparison:
  - Accuracy (domain adaptation, IVR accents)
  - Latency (cold start + streaming)
  - Resource efficiency (CPU/GPU utilization)
- Decision point: Adopt Whisper or the **existing 3rd vendor STT system** for long-term IVR transcription in production

## Role & Contribution

- **Lead (PoC Deployment)**
- Fine-tuned the models hands-on (created data and pipeline)
- Directed benchmarking of Whisper vs GGML
- Defined evaluation protocol (load time, inference time, GPU vs CPU)
- Supervised fine-tuning of Whisper-small with IVR data
- Designed and deployed Torch + FFmpeg + async inference pipeline on OpenShift
- Defined roadmap for comparison with the **existing 3rd vendor STT system** and Genesys