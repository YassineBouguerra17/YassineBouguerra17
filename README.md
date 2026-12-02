<h1>
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: no-preference)" srcset="assets/profile-banner-compact.webp" type="image/webp">
    <source media="(max-width: 600px)" srcset="assets/profile-banner-compact.svg">
    <source media="(prefers-reduced-motion: no-preference)" srcset="assets/profile-banner.webp" type="image/webp">
    <img src="assets/profile-banner.svg" width="936" alt="Yassine Bouguerra, AI Engineer. Agentic AI, retrieval, and applied machine learning.">
  </picture>
</h1>

I build AI systems at ESPRIT that help people review evidence, find relevant information, and plan around real-world constraints.

[Projects](#user-content-selected-ai-projects) · [Toolkit](#user-content-engineering-toolkit) · [Hackathons](#user-content-hackathon-results) · [LinkedIn](https://www.linkedin.com/in/yassine-bouguerra-136353382/)

## Selected AI projects

### [Boussla](https://github.com/omarfh111/Boussla)

**AI-assisted case review for public finance.** Boussla reconciles invoices, payments, and supporting documents. Deterministic rules surface discrepancies, LangGraph coordinates document analysis and retrieval, and reviewers can inspect the evidence and request clarification before making a decision.

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: no-preference)" srcset="assets/boussla-pipeline-compact.webp" type="image/webp">
  <source media="(max-width: 600px)" srcset="assets/boussla-pipeline-compact.svg">
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/boussla-pipeline.webp" type="image/webp">
  <img src="assets/boussla-pipeline.svg" width="936" alt="Boussla workflow. Invoices, payments, and documents feed reconciliation rules and document RAG. A public officer reviews the evidence, requests clarification when needed, and decides.">
</picture>

`LangGraph` · `RAG` · `Document intelligence` · `Human review`

### [FairTrace](https://github.com/omarfh111/FairTrace)

**Explainable credit decision support.** FairTrace uses a LangGraph debate workflow to bring together risk, fairness, and borrower trajectory assessments. Qdrant combines dense and sparse retrieval, a regulatory RAG agent surfaces relevant Central Bank of Tunisia guidance, and LangSmith traces the workflow.

<picture>
  <source media="(max-width: 600px)" srcset="assets/fairtrace-pipeline-compact.svg">
  <img src="assets/fairtrace-pipeline.svg" width="936" alt="FairTrace workflow. Hybrid retrieval supplies case and regulatory evidence to LangGraph agents assessing risk, fairness, and borrower trajectory. The system explains its recommendation and logs a LangSmith trace.">
</picture>

`LangGraph` · `Qdrant` · `Hybrid retrieval` · `LangSmith`

### [BaronsMarket](https://github.com/omarfh111/BaronsMarket)

**AI for supermarket operations and shopping.** YOLO detects products, CLIP embeddings support visual search, and deep learning classifiers assess food freshness. The platform connects these capabilities with a multi-agent RAG assistant through FastAPI and a Flutter interface. [Project demo](https://www.linkedin.com/posts/emna-karray_artificialintelligence-computervision-activity-7461586152978919424-TaV7)

<picture>
  <source media="(max-width: 600px)" srcset="assets/baronsmarket-pipeline-compact.svg">
  <img src="assets/baronsmarket-pipeline.svg" width="936" alt="BaronsMarket visual lookup. YOLO detects items in a product photo, CLIP embeds the detected crops, and FAISS finds matching catalog products with brand and price information.">
</picture>

`YOLO` · `CLIP` · `FAISS` · `PyTorch` · `Multi-agent RAG`

### [MIZUHO](https://github.com/omarfh111/MIZUHO)

**Irrigation planning during power outages.** A simulation and 3D digital twin let users explore how disruptions affect water delivery. A LangGraph assistant answers questions with hybrid retrieval, and the [solar and IoT workbench](https://github.com/omarfh111/MIZUHO/tree/feat/m2-m3-iot-workbench/tools/m2m3) explores energy and telemetry data.

<picture>
  <source media="(max-width: 600px)" srcset="assets/mizuho-pipeline-compact.svg">
  <img src="assets/mizuho-pipeline.svg" width="936" alt="MIZUHO workflow. Site conditions, power limits, and water demand inform baseline and revised irrigation schedules. A digital twin replays both plans so users can compare impacts and ask the RAG assistant about trade-offs.">
</picture>

`LangGraph` · `Hybrid retrieval` · `Digital twin` · `IoT`

## More AI projects

- **[MarketLens](https://github.com/omarfh111/MarketLens)** — A retail intelligence assistant that uses image indexing, hybrid retrieval, and context refinement for conversational product discovery. [Retrieval implementation](https://github.com/omarfh111/MarketLens/tree/pillar_3)
- **[Gabesi-AIGuardian](https://github.com/omarfh111/Gabesi-AIGuardian)** — An environmental intelligence prototype for Gabès that combines geospatial analysis and agentic RAG for pollution monitoring, citizen reporting, and agriculture planning.
- **[SANAD](https://github.com/Asembris/EspritMaratech2026-Barons)** — A voice-first accessibility platform for banking and shopping. It combines a conversational assistant with hands-free navigation for people with limited vision or mobility.
- **[Association Analytics](https://github.com/omarfh111/AI-Powered-Association-Analysis-System)** — Supervised prediction, unsupervised clustering, and Power BI dashboards for exploring France’s national registry of associations.

## Engineering toolkit

- **Agents and evaluation** · Python, LangGraph, and LangSmith for orchestration, regulatory RAG, and workflow traces. [FairTrace evaluation](https://github.com/omarfh111/FairTrace/tree/main/evaluation)
- **Retrieval** · Qdrant for dense and sparse search, FAISS for visual catalog matching. [MarketLens retrieval branch](https://github.com/omarfh111/MarketLens/tree/pillar_3)
- **Computer vision and delivery** · YOLO and CLIP for product recognition and search. FastAPI and Flutter connect the models to the application. [BaronsMarket architecture](https://github.com/omarfh111/BaronsMarket/blob/main/docs/ARCHITECTURE.md)

## Hackathon results

- **Boussla** · Third place, 2026 National Hackathon on AI and Public Finance. [Team announcement](https://tn.linkedin.com/in/omar-fkihhassen)
- **SANAD** · Second place, MaraTech 2026. [Team project](https://github.com/Asembris/EspritMaratech2026-Barons#readme)
- **AEGIS** · Second place, IEEE LUMEN 2.0 SaaS Space Challenge, with a space mission control prototype for orbital tracking, spacecraft diagnostics, and lunar energy scheduling. [Team announcement](https://tn.linkedin.com/in/omar-fkihhassen)
- **FairTrace** · Vectors in Orbit finalist. [Team announcement](https://tn.linkedin.com/in/akramayari/ar)
