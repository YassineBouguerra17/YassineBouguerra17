<img src="assets/ai-engineering-banner.jpg" width="1200" alt="">

<h1 align="center">Yassine Bouguerra</h1>
<p align="center"><strong>AI Engineer</strong> · Agentic systems, retrieval, and applied machine learning</p>
<p align="center">
  <a href="#selected-ai-projects">Projects</a> ·
  <a href="#inside-boussla">System design</a> ·
  <a href="#hackathon-results">Hackathons</a> ·
  <a href="https://www.linkedin.com/in/yassine-bouguerra-136353382/">LinkedIn</a>
</p>

I study engineering at ESPRIT and build AI systems that turn documents, images, and operational data into decisions people can inspect. My work spans multi-agent workflows, retrieval-augmented generation, computer vision, and simulation.

## Selected AI projects

### [Boussla](https://github.com/omarfh111/Boussla)

**AI-assisted case review for public finance.** Boussla reconciles invoices, payments, and supporting documents. Deterministic rules surface discrepancies, LangGraph coordinates document analysis and retrieval, and reviewers can inspect the evidence and request clarification before making a decision.

`LangGraph` · `RAG` · `Document intelligence` · `Human review`

### [FairTrace](https://github.com/omarfh111/FairTrace)

**Explainable credit decision support.** FairTrace uses a LangGraph debate workflow to bring together risk, fairness, and borrower trajectory assessments. Qdrant combines dense and sparse retrieval, a regulatory RAG agent surfaces relevant Central Bank of Tunisia guidance, and LangSmith traces the workflow.

`Multi-agent debate` · `Qdrant` · `Hybrid retrieval` · `LangSmith`

### [BaronsMarket](https://github.com/omarfh111/BaronsMarket)

**AI for supermarket operations and shopping.** YOLO detects products, CLIP embeddings support visual search, and deep learning classifiers assess food freshness. The platform connects these capabilities with a multi-agent RAG assistant through FastAPI and a Flutter interface. [Project demo](https://www.linkedin.com/posts/emna-karray_artificialintelligence-computervision-activity-7461586152978919424-TaV7)

`YOLO` · `CLIP` · `PyTorch` · `Multi-agent RAG`

### [MIZUHO](https://github.com/omarfh111/MIZUHO)

**Irrigation planning during power outages.** A simulation and 3D digital twin let users explore how disruptions affect water delivery. A LangGraph assistant answers questions with hybrid retrieval, and the [solar and IoT workbench](https://github.com/omarfh111/MIZUHO/tree/feat/m2-m3-iot-workbench/tools/m2m3) explores energy and telemetry data.

`LangGraph` · `Hybrid retrieval` · `Digital twin` · `IoT`

## Inside Boussla

Boussla brings rule-based checks and AI-assisted evidence review into one case workflow. The public officer retains the final decision.

```mermaid
flowchart TD
    accTitle: Boussla case review workflow
    accDescr: Case records feed deterministic checks and AI-assisted analysis. Both produce evidence for a public officer to review.
    Records["Invoices, payments, and documents"] --> Checks["Deterministic checks"]
    Records --> Assist["Document analysis and RAG"]
    Checks --> Review["Case review with evidence"]
    Assist --> Review
    Review --> Officer["Public officer decision"]
    classDef input fill:#0f3d3e,stroke:#55d6be,color:#ffffff
    classDef stage fill:#233044,stroke:#8496af,color:#ffffff
    classDef decision fill:#513722,stroke:#edb775,color:#ffffff
    class Records input
    class Checks,Assist,Review stage
    class Officer decision
```

## More AI projects

- **[MarketLens](https://github.com/omarfh111/MarketLens)** — A retail intelligence assistant that uses image indexing, hybrid retrieval, and context refinement for conversational product discovery. [Retrieval implementation](https://github.com/omarfh111/MarketLens/tree/pillar_3)
- **[Gabesi-AIGuardian](https://github.com/omarfh111/Gabesi-AIGuardian)** — An environmental intelligence prototype for Gabès that combines geospatial analysis and agentic RAG for pollution monitoring, citizen reporting, and agriculture planning.
- **[SANAD](https://github.com/Asembris/EspritMaratech2026-Barons)** — A voice-first accessibility platform for banking and shopping. It combines a conversational assistant with hands-free navigation for people with limited vision or mobility.
- **[Association Analytics](https://github.com/omarfh111/AI-Powered-Association-Analysis-System)** — Supervised prediction, unsupervised clustering, and Power BI dashboards for exploring France’s national registry of associations.

## Hackathon results

- **Boussla** · Third place, 2026 National Hackathon on AI and Public Finance. [Team announcement](https://tn.linkedin.com/in/omar-fkihhassen)
- **SANAD** · Second place, MaraTech 2026. [Team project](https://github.com/Asembris/EspritMaratech2026-Barons#readme)
- **AEGIS** · Second place, IEEE LUMEN 2.0 SaaS Space Challenge, with a space mission control prototype for orbital tracking, spacecraft diagnostics, and lunar energy scheduling. [Team announcement](https://tn.linkedin.com/in/omar-fkihhassen)
- **FairTrace** · Vectors in Orbit finalist. [Team announcement](https://tn.linkedin.com/in/akramayari/ar)
