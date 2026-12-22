<p align="left">
  <a href="README.md">English</a> | <a href="README.ko.md">한국어</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg?v=3">
  <img alt="Cheamin Yoon, AI Engineer" src="assets/banner-light.svg?v=3" width="100%">
</picture>

**AI Engineer · Saskatoon, SK, Canada · Open to Relocation (Onsite / Hybrid / Remote)**  
[LinkedIn](https://www.linkedin.com/in/cheamin-yoon-0a35782b7/) · [dbscoals789@gmail.com](mailto:dbscoals789@gmail.com)

AI Engineer with 3+ years of production experience at Geo System Research building LLM agents, RAG pipelines, document AI, and spatiotemporal MLOps systems for Korean public-sector agencies. Focused on grounded data architectures, deterministic quality gates, and reproducible evaluation benchmarks. The repositories below cover production re-implementations, independent tools, and M.E. thesis research.

<br>

## Flagship AI Engineering

**[coastal-hazard-agent](https://github.com/chaeminyoon/coastal-hazard-agent)** · **[Live Demo (EN)](https://coastal-hazard-demo.onrender.com/)** *(cold-starts ~30–60s on free tier)* · Full-stack geospatial analytics workspace built with FastAPI, React/TypeScript, LangGraph, DuckDB, GeoPackage, and MCP. Map polygon selections register a server-enforced `selected_grid` SQL relation so LLMs cannot query out-of-scope data, and generated reports maintain **104** sentence-to-evidence links tracing every claim back to executed SQL and GPKG columns.

**[Parse-Everything](https://github.com/chaeminyoon/Parse-Everything)** · Local-first document parser converting PDFs, scans, and Office files into Markdown and coordinate-grounded JSON (`DocumentIR`) with deterministic verification gates (`auto_accept` / `human_review`, `0.0%` false auto-accept across `8 / 8` trap cases). Recovers merged headers, multi-page tables, and raster/skewed scans via PyMuPDF 2D `TableIR`, local Table Transformer, and PP-OCRv5/Apple Vision rescue — hitting **4,293 / 4,293** exact header-path matches against published US BLS HTML tables (`0 / 4,293` at baseline; `60 / 60` mutations caught), **CER `0.0000` / WER `0.0000` / TEDS `1.0000`** (`16.6 ms` median) on the 6-PDF ground-truth benchmark, and **TEDS `0.9964`** (`GriTS_Top 1.0000`) on 200-DPI scanned PDFs vs. `0.3723` for `pymupdf4llm` (`Spearman ρ = +0.73` human pilot correlation).

**[Data-Analyze-MCP](https://github.com/chaeminyoon/Data-Analyze-MCP)** · FastMCP server exposing **60** data profiling, preprocessing, statistical testing, ML diagnostics, and visualization tools to LLM clients. Deterministic rules pick chart types from column roles, and a zero-dependency palette validator enforces color-vision-deficiency separation and WCAG contrast in pytest across a 4-way Python/pandas CI matrix.

**[RAG-Audit-Pipeline](https://github.com/chaeminyoon/RAG-Audit-Pipeline)** · Local-first data quality auditor that isolates duplicate contamination, hard distractors, and over-cleaning failures (FP1/FP2) before retrieval tuning. Uses two-stage MinHash/LSH + cosine deduplication with KDE-valley dynamic thresholding to prune **19%** of a corpus with zero gold deletions while lifting hybrid NDCG@10 from **0.948 to 0.958** (dense `0.924 -> 0.925`), and validated on a 500-doc **BEIR SciFact** subset (restoring degraded dense `Recall@10` from **0.950 to 0.967** with zero gold loss).

## Knowledge Retrieval & Production MLOps

**[Maritime-GraphRAG](https://github.com/chaeminyoon/Maritime-GraphRAG)** · Two-layer Neo4j knowledge-graph RAG system served with FastAPI and React over 139 KMST maritime casualty adjudications. Upfront LLM routing dropped strict accuracy to **0.45** on a ground-truth multi-hop benchmark, whereas running vector, graph expansion, and Text2Cypher in parallel with an LLM judge reached **0.90** strict accuracy (**0.92** entity recall).

**[Doc-Vectorize-Pipeline](https://github.com/chaeminyoon/Doc-Vectorize-Pipeline)** · Air-gapped ODT-to-pgvector pipeline decomposing government permit records into four normalized tables (documents, chunks, attachments, extracted fields) for combined vector and SQL querying. Includes 9-field rule-based permit extraction, SHA-256 incremental ingestion, mirror-DB sync, and CWE-20/22/XXE hardening.

**[AIS-Traffic-Ops](https://github.com/chaeminyoon/AIS-Traffic-Ops)** *(companion: [AIS-Traffic-Model](https://github.com/chaeminyoon/AIS-Traffic-Model))* · End-to-end maritime traffic forecasting and MLOps stack (MLflow, FastAPI symlink hot-reload, Prometheus, Grafana, SQLite inference logs). Evaluating inverse-transformed predictions on actual 66x66 grids, a 335,741-parameter gated spatial U-Net (`v16`) reached occupancy **F1 0.55**, **SSIM 0.78**, and **R2 0.50**, up from the ConvLSTM baseline (`v1`: `F1 0.33`, `SSIM 0.72`, `R2 0.35`).

## Earlier ML & Anomaly Detection Research

**[CBM-Anomaly-Dashboard](https://github.com/chaeminyoon/CBM-Anomaly-Dashboard)** · Unsupervised propulsion-shaft vibration monitoring (Isolation Forest, Dense AE, LSTM-AE tracked in MLflow and served via Streamlit) evaluated against a physics-informed 4-fault synthetic benchmark (**F1 0.93 / PR-AUC 0.975**) with RPM-conditional thresholding.

**[Vehicle-Anomaly-Algorithm](https://github.com/chaeminyoon/Vehicle-Anomaly-Algorithm)** *(M.E. Thesis)* · CCTV trajectory anomaly detection across 40 road sites; 15 controlled experiments evolved an LSTM-AE baseline (**F1 0.25**) into a lane-relative rule + AE hybrid detector (**F1 0.85 / PR-AUC 0.97**; wrong-way 100%, sudden-stop 89%, zigzag 70%, lane-cross 46%).

<br>

## Education & Publications

M.E. in Big Data Analytics, Graduate School of Engineering, Inha University (2025)  
Thesis: [Improving the Accuracy of Vehicle Anomalous Trajectory Identification Using an LSTM Autoencoder](https://www.riss.kr/search/detail/DetailView.do?p_mat_type=be54d9b8bc7cdb09&control_no=0905896a51efffbaffe0bdc3ef48d419)  
Poster (First & Corresponding Author): *"A Study on Ship Density Prediction Using ConvLSTM and Attention Mechanism"*, Korea Hydrographic Society (Nov 2024)

## Stack

| | |
|:--|:--|
| **Languages** | Python · SQL · TypeScript |
| **LLM · Agents** | LangGraph · FastMCP · Neo4j · Text2Cypher · BGE-M3 · BM25 + RRF · MinHash/LSH · LangSmith |
| **Modelling** | TensorFlow / Keras · scikit-learn · Sentence-Transformers (PyTorch) · ConvLSTM · U-Net · Autoencoders · YOLOv8 |
| **Data · Storage** | DuckDB · GeoPackage · PostgreSQL + pgvector · Redis / RQ · SQLite · SQLAlchemy · PyMuPDF · lxml |
| **Serving · Ops** | FastAPI · React · Nginx · Docker · MLflow · Prometheus · Grafana · Streamlit · pytest · GitHub Actions |

---

Saskatoon, SK, Canada · Open to Relocation (Onsite / Hybrid / Remote)  
[LinkedIn](https://www.linkedin.com/in/cheamin-yoon-0a35782b7/) · [dbscoals789@gmail.com](mailto:dbscoals789@gmail.com)
