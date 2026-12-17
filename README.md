<p align="center">
  <img src="assets/header.svg" width="100%" alt="Mustafa Altekin, AI Engineer: LLMs, computer vision and MLOps. Taking AI systems from prototype to production.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mustafaaltekin/"><img src="https://img.shields.io/badge/LinkedIn-mustafaaltekin-0A66C2?style=flat-square" alt="LinkedIn: mustafaaltekin"></a>
  <img src="https://img.shields.io/badge/AI%20Engineer-%C3%96zdilek%20Holding-111418?style=flat-square" alt="AI Engineer at Özdilek Holding">
  <img src="https://img.shields.io/badge/MSc-Intelligent%20Systems%20Engineering-111418?style=flat-square" alt="MSc student, Intelligent Systems Engineering">
</p>

I build AI systems that run in production: vision-language models on live camera streams, LLM applications that keep working when a model fails, and forecasting services that retrain themselves every night. I work as an AI Engineer at Özdilek Holding and study for an MSc in Intelligent Systems Engineering at Bursa Technical University.

## What I work on

- **Computer vision:** detection, pose estimation, OCR and vision-language models on live camera streams
- **LLM applications:** on-prem RAG, AI briefings over structured data, and AI features inside business apps
- **Making AI dependable:** failover between self-hosted and cloud models, output validation, number checks on AI-written text and PII redaction
- **Forecasting and MLOps:** nightly retraining, experiment tracking, model rollback and accuracy alerts

## Selected work

Company projects. The code is private.

| Project | What I did | Stack |
| --- | --- | --- |
| Restaurant table monitoring | Built a real-time computer-vision system with YOLO, pose estimation, a VLM judge and replay-based evaluation | Python, YOLO, VLMs, FastAPI, Angular |
| Retail shelf quality monitoring | Rebuilt a prototype into a multi-store VLM service with low-noise alerting and LLM failover | FastAPI, vLLM, LiteLLM, Kubernetes |
| Store document digitization | Rebuilt an OCR prototype into a production service that flags uncertain reads instead of guessing | YOLO11, OpenCV, OCR, FastAPI |
| Enterprise document Q&A | Drove production hardening of a multimodal RAG assistant: LLM failover, safe ingestion, zero-downtime migration | Haystack, Weaviate, vLLM |
| Market report AI analysis | Built hybrid analytics with LLM briefings, checking every AI-written figure against the source | FastAPI, Angular, LLMs |
| Multi-location demand forecasting | Built a nightly-retrained forecasting service with MLflow tracking, rollback and accuracy alerts | LightGBM, FastAPI, MLflow |
| AI-assisted project management | Built .NET microservices with a RAG work-package generator, validation and PII redaction | .NET, RabbitMQ, RAG, Angular |
| Model-assisted auto-labeling | Built a pre-label and human-review loop with live training monitoring for object detection | PyTorch, YOLOX, .NET, Angular |

## Personal projects

| Project | What it does | Stack |
| --- | --- | --- |
| [ai-trainer](https://github.com/mustafaaltekin16/ai-trainer) | No-code image-classification training in the browser: 20+ models, live training progress, K-fold validation, ROC/AUC and confusion matrices, AI-written result summaries and PDF/Word reports | Python, Keras, YOLO, Gemini API |
| [telegram-new-bot](https://github.com/mustafaaltekin16/telegram-new-bot) | Telegram tech-news bot that collects AI, software, cloud and security news from ~50 sources, ranks it with Gemini and posts short Turkish summaries | Python, Docker, Gemini API |

## Tech

<p>
  <img src="https://img.shields.io/badge/Python-111418?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-111418?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/OpenCV-111418?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/vLLM-111418?style=flat-square" alt="vLLM">
  <img src="https://img.shields.io/badge/LightGBM-111418?style=flat-square" alt="LightGBM">
  <img src="https://img.shields.io/badge/MLflow-111418?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow">
  <img src="https://img.shields.io/badge/FastAPI-111418?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/.NET-111418?style=flat-square&logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/Angular-111418?style=flat-square&logo=angular&logoColor=white" alt="Angular">
  <img src="https://img.shields.io/badge/PostgreSQL-111418?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-111418?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Kubernetes-111418?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Helm-111418?style=flat-square&logo=helm&logoColor=white" alt="Helm">
</p>

## Coming next

Small, self-contained open-source tools from what I learned at work, written from scratch on public data: LLM failover between self-hosted and cloud models, checking numbers in LLM output, and calibrating LLM judges.
