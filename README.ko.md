<p align="left">
  <a href="README.md">English</a> | <a href="README.ko.md">한국어</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg?v=3">
  <img alt="윤채민, AI 엔지니어" src="assets/banner-light.svg?v=3" width="100%">
</picture>

**AI 엔지니어 · 캐나다 Saskatoon · 이주 가능 (온사이트 / 하이브리드 / 리모트)**  
[LinkedIn](https://www.linkedin.com/in/cheamin-yoon-0a35782b7/) · [dbscoals789@gmail.com](mailto:dbscoals789@gmail.com)

(주)지오시스템리서치에서 3년 이상 공공기관 대상 LLM 에이전트, RAG 파이프라인, 문서 AI, 시공간 MLOps 시스템을 설계·운영했습니다. SQL 근거 추적, 결정적 품질 게이트, 재현 가능한 평가 벤치마크에 집중하며, 아래 저장소는 실무 포트폴리오 재구현, 독립 도구, 석사 연구를 정리한 것입니다.

<br>

## Flagship AI Engineering

**[coastal-hazard-agent](https://github.com/chaeminyoon/coastal-hazard-agent)** · **[Live Demo (EN)](https://coastal-hazard-demo.onrender.com/)** *(무료 티어 절전 후 첫 접속 시 약 30~60초 기동)* · FastAPI, React/TypeScript, LangGraph, DuckDB, GeoPackage, MCP로 구축한 대화형 공간분석 워크스페이스입니다. 지도에서 선택한 영역이 서버에서 강제되는 `selected_grid` SQL 테이블로 등록되어 범위 밖 조회를 차단하고, 생성된 보고서의 문장마다 실행 SQL과 GPKG 필드까지 **104개** 문장-근거 연결을 제공합니다.

**[Parse-Everything](https://github.com/chaeminyoon/Parse-Everything)** · PDF, 스캔 문서, 오피스 파일을 Markdown과 좌표 근거가 포함된 JSON(`DocumentIR`)으로 변환하고 결정적 검증 게이트(`auto_accept` / `human_review`, 함정 케이스 `8 / 8` 오승인 `0.0%`)를 적용하는 로컬 우선 문서 파서입니다. PyMuPDF 2D `TableIR`, 로컬 Table Transformer, PP-OCRv5/Apple Vision 복구를 결합해 병합 헤더·다페이지 표·기울어진 스캔을 복원하며, 미국 노동통계국(BLS) 공식 HTML 기준 **4,293 / 4,293** 헤더 경로 완전 일치(초기 `0 / 4,293`, 변조 `60 / 60` 탐지), 6종 PDF Ground-Truth 벤치마크 **CER `0.0000` / WER `0.0000` / TEDS `1.0000`**(중앙값 `16.6 ms`), 200 DPI 스캔 PDF 4종 평균 **TEDS `0.9964`**(`GriTS_Top 1.0000`, `pymupdf4llm` `0.3723` 대비)와 사람 평가 파일럿 상관(**Spearman `ρ = +0.73`**)을 검증했습니다.

**[Data-Analyze-MCP](https://github.com/chaeminyoon/Data-Analyze-MCP)** · LLM 클라이언트에 데이터 프로파일링, 전처리, 통계 검정, ML 진단, 시각화 도구 **60개**를 제공하는 FastMCP 서버입니다. 결정적 규칙이 컬럼 역할에 따라 차트를 추천하고, 외부 의존성 없는 팔레트 검증기가 색각이상 시뮬레이션과 WCAG 명도 대비를 4-way Python/pandas CI 매트릭스의 pytest 게이트로 강제합니다.

**[RAG-Audit-Pipeline](https://github.com/chaeminyoon/RAG-Audit-Pipeline)** · 검색 튜닝 이전에 중복 오염, hard distractor, 과도한 클리닝으로 인한 정답 유실(FP1/FP2)을 진단·수리하는 로컬 우선 RAG 데이터 품질 감사 도구입니다. MinHash/LSH + 코사인 2단계 중복 탐지와 KDE-valley 동적 임계값 추정으로 정답 문서 오삭제 **0건**을 유지하며 코퍼스를 **19%** 줄여 하이브리드 NDCG@10을 **0.948에서 0.958**(dense `0.924 -> 0.925`)로 높였고, 500문서 **BEIR SciFact** 실데이터 검증에서도 손상된 코퍼스의 dense `Recall@10`을 **0.950에서 0.967**(정답 유실 0건)로 복원했습니다.

## Knowledge Retrieval & Production MLOps

**[Maritime-GraphRAG](https://github.com/chaeminyoon/Maritime-GraphRAG)** · 해양안전심판원 재결서 139건을 대상으로 FastAPI와 React 위에서 동작하는 2계층 Neo4j 지식그래프 RAG 시스템입니다. 정답 있는 멀티홉 벤치마크에서 사전 LLM 라우터는 strict accuracy가 **0.45**로 하락한 반면, 벡터·그래프 확장·Text2Cypher를 병렬 실행하고 LLM 심판이 근거를 선택하는 앙상블은 **0.90**(엔티티 recall **0.92**)을 달성했습니다.

**[Doc-Vectorize-Pipeline](https://github.com/chaeminyoon/Doc-Vectorize-Pipeline)** · 폐쇄망 환경에서 정부 허가 공문을 문서·청크·첨부·허가정보 4개 정규화 테이블로 적재해 벡터 검색과 조건 SQL 질의를 함께 지원하는 ODT-to-pgvector 파이프라인입니다. 9개 허가 필드 규칙 추출, SHA-256 증분 적재, 미러 DB 동기화, CWE-20/22/XXE 보안 코딩을 구현했습니다.

**[AIS-Traffic-Ops](https://github.com/chaeminyoon/AIS-Traffic-Ops)** *(모델 연구 동반 레포: [AIS-Traffic-Model](https://github.com/chaeminyoon/AIS-Traffic-Model))* · 단기 해상교통량 예측과 MLOps 운영(MLflow, FastAPI 심링크 hot-reload, Prometheus, Grafana, SQLite 추론 로그)을 통합한 시스템입니다. 실제 66x66 격자 스케일로 역변환해 평가한 결과, 335,741 파라미터의 gated spatial U-Net(`v16`)이 ConvLSTM 베이스라인(`v1`: 점유 F1 `0.33`, SSIM `0.72`, R2 `0.35`) 대비 **점유 F1 0.55 · SSIM 0.78 · R2 0.50**을 달성했습니다.

## Earlier ML & Anomaly Detection Research

**[CBM-Anomaly-Dashboard](https://github.com/chaeminyoon/CBM-Anomaly-Dashboard)** · 선박 추진축 진동 비지도 이상탐지(Isolation Forest, Dense AE, LSTM-AE)를 MLflow 추적과 Streamlit 대시보드로 구현하고, 물리 기반 4종 결함 합성 벤치마크(Dense AE **F1 0.93 / PR-AUC 0.975**)와 RPM 조건부 임계값 보정을 검증했습니다.

**[Vehicle-Anomaly-Algorithm](https://github.com/chaeminyoon/Vehicle-Anomaly-Algorithm)** *(공학석사 학위논문)* · 40개 지점 도로 CCTV 차량 궤적 이상탐지 연구로, 15차례 통제 실험을 거쳐 LSTM-AE 베이스라인(**F1 0.25**)을 차로 상대 규칙 + AE 하이브리드 탐지기(**F1 0.85 / PR-AUC 0.97**; 역주행 100%, 급정거 89%, 지그재그 70%, 차로횡단 46%)로 발전시켰습니다.

<br>

## 학력 및 발표 실적

인하대학교 공학대학원 미래융합기술학과 빅데이터애널리틱스 전공, 공학석사 (2025)  
논문: [LSTM 오토인코더를 활용한 차량 이상 궤적 식별 정확도 향상에 관한 연구](https://www.riss.kr/search/detail/DetailView.do?p_mat_type=be54d9b8bc7cdb09&control_no=0905896a51efffbaffe0bdc3ef48d419)  
학회 포스터 (제1저자·교신저자): *"ConvLSTM과 Attention구조를 활용한 선박밀집도 예측"*, 한국수로학회 (2024년 11월)

## 기술 스택

| | |
|:--|:--|
| **언어** | Python · SQL · TypeScript |
| **LLM · 에이전트** | LangGraph · FastMCP · Neo4j · Text2Cypher · BGE-M3 · BM25 + RRF · MinHash/LSH · LangSmith |
| **모델링** | TensorFlow / Keras · scikit-learn · Sentence-Transformers (PyTorch) · ConvLSTM · U-Net · Autoencoders · YOLOv8 |
| **데이터 · 저장소** | DuckDB · GeoPackage · PostgreSQL + pgvector · Redis / RQ · SQLite · SQLAlchemy · PyMuPDF · lxml |
| **서빙 · 운영** | FastAPI · React · Nginx · Docker · MLflow · Prometheus · Grafana · Streamlit · pytest · GitHub Actions |

---

캐나다 Saskatoon, SK · 이주 가능 (온사이트 / 하이브리드 / 리모트)  
[LinkedIn](https://www.linkedin.com/in/cheamin-yoon-0a35782b7/) · [dbscoals789@gmail.com](mailto:dbscoals789@gmail.com)
