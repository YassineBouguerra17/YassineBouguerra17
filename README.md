<h1>
  <picture>
    <source media="(max-width: 600px)" srcset="assets/garage-quiet-compact.jpg">
    <img src="assets/garage-quiet.jpg" width="936" alt="Yassine Bouguerra, AI Engineer. Agentic AI, RAG, and applied machine learning.">
  </picture>
</h1>

I’m an AI engineering student at ESPRIT. I build Python systems for serving models, retrieving evidence, and evaluating decisions under real-world constraints.

[Gateway](#user-content-api-and-ai-gateway) · [Projects](#user-content-selected-ai-projects) · [Tech stack](#user-content-tech-stack) · [Code samples](#user-content-code-samples) · [Hackathons](#user-content-hackathon-results) · [LinkedIn](https://www.linkedin.com/in/yassine-bouguerra-136353382/)

```yaml
engineering:
  serve: [Python, FastAPI, APISIX]
  retrieve: [LangGraph, Qdrant, FAISS]
  evaluate: [forecast baselines, failure tests]
```

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/pit-lane-static.svg">
  <img src="assets/pit-lane.gif" width="936" alt="">
</picture>

## API and AI gateway<img src="assets/garage-engine.svg" width="26" height="24" align="absmiddle" alt="">

**NEXT STEP internship · June–August 2026.** The gateway routes REST APIs and OpenAI-compatible model traffic, including a local model served through Ollama. I built the FastAPI control plane for Apache APISIX and implemented application quotas, model fallback, and monitoring. I tested the Docker-based prototype against failure scenarios.

![Python](assets/stack/python.svg) ![FastAPI](assets/stack/fastapi.svg) ![Apache APISIX](assets/stack/apache-apisix.svg) ![Ollama](assets/stack/ollama.svg) ![Docker](assets/stack/docker.svg) ![Prometheus](assets/stack/prometheus.svg) ![Grafana](assets/stack/grafana.svg)

## Selected AI projects<img src="assets/garage-gauge.svg" width="26" height="24" align="absmiddle" alt="">

### [Boussla](https://github.com/omarfh111/Boussla)

**AI-assisted case review for public finance.** Boussla reconciles invoices, payments, and supporting documents. Deterministic rules surface discrepancies, LangGraph coordinates document analysis and retrieval, and reviewers can inspect the evidence and request clarification before making a decision.

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: no-preference)" srcset="assets/boussla-pipeline-compact.webp" type="image/webp">
  <source media="(max-width: 600px)" srcset="assets/boussla-pipeline-compact.svg">
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/boussla-pipeline.webp" type="image/webp">
  <img src="assets/boussla-pipeline.svg" width="936" alt="Boussla workflow. Invoices, payments, and documents feed reconciliation rules and document RAG. A public officer reviews the evidence, requests clarification when needed, and decides.">
</picture>

![LangGraph](assets/stack/langgraph.svg) ![RAG](assets/stack/rag.svg) ![React](assets/stack/react.svg) ![TypeScript](assets/stack/typescript.svg)

### [FairTrace](https://github.com/omarfh111/FairTrace)

**Explainable credit decision support.** FairTrace uses a LangGraph debate workflow to bring together risk, fairness, and borrower trajectory assessments. Qdrant combines dense and sparse retrieval, a regulatory RAG agent surfaces relevant Central Bank of Tunisia guidance, and LangSmith traces the workflow.

<picture>
  <source media="(max-width: 600px)" srcset="assets/fairtrace-pipeline-compact.svg">
  <img src="assets/fairtrace-pipeline.svg" width="936" alt="FairTrace workflow. Hybrid retrieval supplies case and regulatory evidence to LangGraph agents assessing risk, fairness, and borrower trajectory. The system explains its recommendation and logs a LangSmith trace.">
</picture>

![LangGraph](assets/stack/langgraph.svg) ![Qdrant](assets/stack/qdrant.svg) ![LangSmith](assets/stack/langsmith.svg) ![RAG](assets/stack/rag.svg)

### [BaronsMarket](https://github.com/omarfh111/BaronsMarket)

**AI for supermarket operations and shopping.** YOLO detects products, CLIP embeddings support visual search, and deep learning classifiers assess food freshness. The platform connects these capabilities with a multi-agent RAG assistant through FastAPI and a Flutter interface. [Project demo](https://www.linkedin.com/posts/emna-karray_artificialintelligence-computervision-activity-7461586152978919424-TaV7)

<picture>
  <source media="(max-width: 600px)" srcset="assets/baronsmarket-pipeline-compact.svg">
  <img src="assets/baronsmarket-pipeline.svg" width="936" alt="BaronsMarket visual lookup. YOLO detects items in a product photo, CLIP embeds the detected crops, and FAISS finds matching catalog products with brand and price information.">
</picture>

![YOLO](assets/stack/yolo.svg) ![CLIP](assets/stack/clip.svg) ![FAISS](assets/stack/faiss.svg) ![PyTorch](assets/stack/pytorch.svg) ![Flutter](assets/stack/flutter.svg)

### [MIZUHO](https://github.com/omarfh111/MIZUHO)

**Irrigation planning during power outages.** A simulation and 3D digital twin let users explore how disruptions affect water delivery. A LangGraph assistant answers questions with hybrid retrieval, and the [solar and IoT workbench](https://github.com/omarfh111/MIZUHO/tree/feat/m2-m3-iot-workbench/tools/m2m3) explores energy and telemetry data.

<picture>
  <source media="(max-width: 600px)" srcset="assets/mizuho-pipeline-compact.svg">
  <img src="assets/mizuho-pipeline.svg" width="936" alt="MIZUHO workflow. Site conditions, power limits, and water demand inform baseline and revised irrigation schedules. A digital twin replays both plans so users can compare impacts and ask the RAG assistant about trade-offs.">
</picture>

![Python](assets/stack/python.svg) ![LangGraph](assets/stack/langgraph.svg) ![Qdrant](assets/stack/qdrant.svg) ![NVIDIA Nemotron](assets/stack/nemotron.svg)

<details>
<summary>Run a forecast on the bundled MIZUHO telemetry</summary>

From `tools/m2m3` on the workbench branch, follow the setup instructions and run this command with the workbench’s Python environment active.

```bash
python -m mizu_energy forecast \
  --site jendouba-pilote \
  --telemetry data/telemetry/sample.csv \
  --as-of 2026-11-20T18:00:00+01:00
```

The workbench produces a 24-hour load forecast. Its evaluation compares ridge regression with a same-hour-last-week baseline, and it reports `insufficient_history` when the input is too sparse. [Setup and sample data](https://github.com/omarfh111/MIZUHO/tree/feat/m2-m3-iot-workbench/tools/m2m3#readme) · [Forecast tests](https://github.com/omarfh111/MIZUHO/blob/729e84dab86252cc79d4b059a31958ff585e604c/tools/m2m3/tests/test_forecast.py)

</details>

## More AI projects<img src="assets/garage-wheel.svg" width="26" height="24" align="absmiddle" alt="">

- **[MarketLens](https://github.com/omarfh111/MarketLens)** — A retail intelligence assistant that uses image indexing, hybrid retrieval, and context refinement for conversational product discovery. [Retrieval implementation](https://github.com/omarfh111/MarketLens/tree/pillar_3)
- **[Gabesi-AIGuardian](https://github.com/omarfh111/Gabesi-AIGuardian)** — An environmental intelligence prototype for Gabès that combines geospatial analysis and agentic RAG for pollution monitoring, citizen reporting, and agriculture planning.
- **[SANAD](https://github.com/Asembris/EspritMaratech2026-Barons)** — A voice-first accessibility platform for banking and shopping. It combines a conversational assistant with hands-free navigation for people with limited vision or mobility.
- **[Association Analytics](https://github.com/omarfh111/AI-Powered-Association-Analysis-System)** — Supervised prediction, unsupervised clustering, and Power BI dashboards for exploring France’s national registry of associations.

## Code samples<img src="assets/garage-wrench.svg" width="26" height="24" align="absmiddle" alt="">

- **Forecast evaluation** · Compare a ridge model with a seasonal baseline and check how forecasts behave with limited data. [MIZUHO forecast tests](https://github.com/omarfh111/MIZUHO/blob/729e84dab86252cc79d4b059a31958ff585e604c/tools/m2m3/tests/test_forecast.py)
- **Hybrid retrieval** · Combine search modes, refine the context, and check confidence before using catalog matches. [MarketLens implementation](https://github.com/omarfh111/MarketLens/commit/d0c26c813031dc5c8536818ee5892729d16ce578)
- **Evidence provenance** · Surface where an observation came from and what evidence is still needed in a review interface. [Boussla implementation](https://github.com/omarfh111/Boussla/commit/1b6e4691e108)

## Hackathon results<img src="assets/garage-flag.svg" width="26" height="24" align="absmiddle" alt="">

- **Boussla** · Third place, 2026 National Hackathon on AI and Public Finance. [Team announcement](https://tn.linkedin.com/in/omar-fkihhassen)
- **SANAD** · Second place, MaraTech 2026. [Team project](https://github.com/Asembris/EspritMaratech2026-Barons#readme)
- **AEGIS** · Second place, IEEE LUMEN 2.0 SaaS Space Challenge, with a space mission control prototype for orbital tracking, spacecraft diagnostics, and lunar energy scheduling. [Team announcement](https://tn.linkedin.com/in/omar-fkihhassen)
- **FairTrace** · Vectors in Orbit finalist. [Team announcement](https://tn.linkedin.com/in/akramayari/ar)

## Tech stack

Tools from my internship, coursework, and team projects.

**Languages**<br>
![Python](assets/stack/python.svg) ![TypeScript](assets/stack/typescript.svg) ![JavaScript](assets/stack/javascript.svg) ![SQL](assets/stack/sql.svg) ![C](assets/stack/c.svg) ![C++](assets/stack/cpp.svg)

**AI agents and retrieval**<br>
![LangGraph](assets/stack/langgraph.svg) ![LangChain](assets/stack/langchain.svg) ![LangSmith](assets/stack/langsmith.svg) ![RAG](assets/stack/rag.svg) ![Qdrant](assets/stack/qdrant.svg) ![FAISS](assets/stack/faiss.svg) ![Ollama](assets/stack/ollama.svg) ![NVIDIA Nemotron](assets/stack/nemotron.svg)

**Machine learning, vision, and analytics**<br>
![PyTorch](assets/stack/pytorch.svg) ![scikit-learn](assets/stack/scikit-learn.svg) ![YOLO](assets/stack/yolo.svg) ![CLIP](assets/stack/clip.svg) ![Power BI](assets/stack/power-bi.svg)

**Backend and data**<br>
![FastAPI](assets/stack/fastapi.svg) ![Apache APISIX](assets/stack/apache-apisix.svg) ![Django](assets/stack/django.svg) ![PostgreSQL](assets/stack/postgresql.svg) ![Redis](assets/stack/redis.svg)

**Interfaces**<br>
![React](assets/stack/react.svg) ![Vite](assets/stack/vite.svg) ![Flutter](assets/stack/flutter.svg)

**Containers and observability**<br>
![Docker](assets/stack/docker.svg) ![Prometheus](assets/stack/prometheus.svg) ![Grafana](assets/stack/grafana.svg)
