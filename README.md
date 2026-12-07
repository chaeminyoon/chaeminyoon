<p align="left">
  <a href="README.md">English</a> | <a href="README.ko.md">한국어</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg?v=2">
  <img alt="Chaemin Yoon, AI Engineer" src="assets/banner-light.svg?v=2" width="100%">
</picture>

**AI Engineer in Canada**  
[LinkedIn](https://www.linkedin.com/in/chaemin-yoon-0a35782b7/) · [dbscoals789@gmail.com](mailto:dbscoals789@gmail.com)

I look at the structure of the problem and the data before picking a model. Documents have hierarchy, traffic has geometry, accident records have causation.
Three years in at GeoSystem Research, I lead the company's AI transition, and everything below came out of that work.

<br>

## Agentic analytics

**[coastal-hazard-agent](https://github.com/chaeminyoon/coastal-hazard-agent)** · GIS selections, DuckDB queries, charts, and report writing usually live in separate tools.
I built a FastAPI + React/TypeScript + LangGraph + MCP workspace where a map selection registers a server-enforced `selected_grid` SQL table so LLMs cannot query out-of-scope data, and every report sentence links back to executed SQL and GPKG fields (**104** sentence-to-evidence links).

## Document AI

**[Parse-Everything](https://github.com/chaeminyoon/Parse-Everything)** · Existing parsers broke the tables in Korean environmental-impact reports.
Switching parsers only moved the breakage.
So I built a loop that scores its own output, routes each repair by what broke, and rolls back the moment a repair makes the score worse.
On a document missing half its body text, quality goes from **0.41 to 0.93**.

**[Doc-Vectorize-Pipeline](https://github.com/chaeminyoon/Doc-Vectorize-Pipeline)** · Government documents, updated daily and processed on an air-gapped server.
Each one is split across four tables, one for the document itself and the rest for chunks, attachments, and the permit fields pulled out of the text, so that embedding search and structured queries run against the same record.
Includes 9-field rule-based permit extraction, SHA-256 incremental ingestion, CWE-20/22/XXE security hardening, and a CI-tested pipeline.

## Spatiotemporal forecasting

**[AIS-Traffic-Ops](https://github.com/chaeminyoon/AIS-Traffic-Ops)** · MLflow tracks experiments, but it won't tell you whether the model sitting in the registry is the one currently being served, and experiments, serving, and monitoring each lived on a different screen.
So I put the registry, model architecture, training convergence, prediction comparison, and system connection status for every version on one screen.
Promotion is a change to the `production` symlink, and the FastAPI server picks that up and swaps the model in without a restart.

**[AIS-Traffic-Model](https://github.com/chaeminyoon/AIS-Traffic-Model)** · Twelve AIS frames at five-minute intervals go in, the next traffic map comes out.
Most cells are empty, so loss couldn't tell me much. I built a standard that inverse-transforms predictions back to real traffic scale and compares them against the actual grid, then ranked versions on occupancy F1 and SSIM.
Compared against the ConvLSTM baseline (`v1`: occupancy F1 0.33, R2 0.35) and a 3-epoch flatten lower bound (`v3`: F1 0.17, SSIM 0.56), adding temporal attention and a gated spatial U-Net decoder at 335,741 parameters reached **F1 0.55**, **SSIM 0.78**, and **R2 0.50** (`v16`).

## Retrieval

**[Maritime-GraphRAG](https://github.com/chaeminyoon/Maritime-GraphRAG)** · "Which carriers send container ships to Busan?" is a join.
Vector search doesn't do joins.
So I built a two-layer Neo4j graph over documents and typed entities, and measured it on synthetic data with known answers: vector 0.70, Text2Cypher **0.85** (but 0 on 3-hop), while an upfront LLM router dropped strict accuracy to **0.45**.
Running all three retrievers in parallel and letting an LLM judge select the best-supported context raised strict accuracy to **0.90** (entity recall **0.92**).

**[RAG-Audit-Pipeline](https://github.com/chaeminyoon/RAG-Audit-Pipeline)** · When retrieval quality drops, the cause is usually the data rather than the model.
Duplicates go through MinHash/LSH first to narrow the candidate pairs, then only those candidates get checked by embedding cosine, and only pairs above a threshold calibrated for that model are removed.
Cleaning removed **19%** of the corpus while hybrid NDCG@10 rose from **0.948 to 0.958** (dense 0.924 → 0.925). Not one gold document was deleted by mistake.

## Anomaly detection

**[Vehicle-Anomaly-Algorithm](https://github.com/chaeminyoon/Vehicle-Anomaly-Algorithm)** · Wrong-way driving, sudden stops, zigzagging, and lane-crossing, found in vehicle tracks from CCTV at 40 sites.
A baseline LSTM autoencoder scored F1 0.25. Adding lane-relative coordinates, a 2D direction field, and lane-crossing counts brought that to **F1 0.85 / PR-AUC 0.97**.
By type it catches wrong-way at 100%, sudden stops at 89%, zigzagging at 70%, and lane-crossing at 46%.

**[CBM-Anomaly-Dashboard](https://github.com/chaeminyoon/CBM-Anomaly-Dashboard)** · Propulsion-shaft vibration comes without labels.
So the scoring standard runs on synthetic data where both normal and faulty are known, with four classic rotating-machinery faults injected from their physical signatures: unbalance, misalignment, bearing wear, and looseness.
Thresholds come from the 95th percentile of normal scores alone, never tuned on test labels.
A dense autoencoder reached **F1 0.93 / PR-AUC 0.975** and caught unbalance and misalignment at 100%.

## Tools

**[Data-Analyze-MCP](https://github.com/chaeminyoon/Data-Analyze-MCP)** · **Sixty** data-analysis tools any LLM can call.
It profiles, cleans, and plots automatically, picking a chart type that fits the data, and every palette it draws with has to clear color-vision-deficiency simulation and background-contrast checks that pytest runs in CI on every commit.

<br>

## Education

M.E., Big Data Analytics Program, Graduate School of Engineering, Inha University (2025)  
Thesis: Improving the Accuracy of Vehicle Anomalous Trajectory Identification Using an LSTM Autoencoder

## Stack

| | |
|:--|:--|
| **Languages** | Python · SQL · TypeScript |
| **Modelling** | TensorFlow / Keras · PyTorch · scikit-learn · ConvLSTM · U-Net · autoencoders · YOLOv8 |
| **LLM · retrieval** | LangGraph · Neo4j · Text2Cypher · BGE-M3 · BM25 + dense RRF · MinHash/LSH · LangSmith |
| **Data** | PostgreSQL + pgvector · SQLite · SQLAlchemy · PyMuPDF · lxml · Surya OCR |
| **Serving · ops** | FastAPI · Docker · MLflow · Prometheus · Grafana · Streamlit · pytest · CI |

---

I'm looking for AI engineering work in Canada. The IEC working holiday permit means I can start without sponsorship.  
[LinkedIn](https://www.linkedin.com/in/chaemin-yoon-0a35782b7/) · [dbscoals789@gmail.com](mailto:dbscoals789@gmail.com)
