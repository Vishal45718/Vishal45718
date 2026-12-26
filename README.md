<!--
  Vishal Varukolu — GitHub Profile README
  Live profile snapshot: assets/profile-dashboard.svg
  Generator: scripts/generate_profile_dashboard.py
  Schedule:  .github/workflows/profile-dashboard.yml
  Images in assets/: IITH.png, contact-cat.png, cat_1.png
  Badge palette: background 172033, logo/accent 67E8A5 (matches the dashboard)
-->

<div align="center">

<img src="./assets/IITH.png" width="120" alt="Indian Institute of Technology Hyderabad logo"/>

# Vishal Varukolu

**CSE @ IIT Hyderabad · Class of 2027**

`systems & distributed AI` · `applied AI & agents` · `full-stack & infra` · `compilers`

<br/>

<a href="https://github.com/Vishal45718">
  <img src="./assets/profile-dashboard.svg" width="100%" alt="Terminal-style GitHub dashboard showing public repositories, stars, forks, and followers"/>
</a>

<sub><code>vishal@iith:~$ ./profile --snapshot</code> · public GitHub metrics · refreshed daily</sub>

</div>

---

## `01 / whoami`

I like working close to the metal and tracing problems across the stack—from compiler passes, concurrency locks, and multi-agent graphs to distributed GPU training and full-stack apps.

| | |
|:--|:--|
| **Currently building** | Fail-slow diagnostics for distributed training, geospatial change detection, and transactional backends |
| **Engineering philosophy** | Small, testable components; explicit trade-offs; measurements over unbenchmarked claims of scale |
| **Research ID** | [ORCID 0009-0003-0045-4950](https://orcid.org/0009-0003-0045-4950) |

---

## `02 / selected-work`

### Systems, Compilers & Distributed Training

#### [TrainPluse](https://github.com/ErSrivastava10/TrainPluse)
*Distributed training observability & fault localization*

Lightweight fault-localization pipeline for multi-node LLM training combining iteration-time change detection, component-level anomaly scores, and dependency-aware reasoning to pinpoint fail-slow bottlenecks.

- **100% single-fault localization accuracy**
- **Under 1% runtime overhead** vs. **2.18%** for the PyTorch profiler
- Evaluated on a **4-node cluster** fine-tuning **Llama 3 8B** · Under submission to **ACM SIGMETRICS 2027**

**Stack:** `Python` · `PyTorch DDP` · `Distributed GPU training`

#### [LAOP Compiler](https://github.com/Vishal45718/LAOP-compiler)
*Domain-specific compiler backend*

Compiles high-level linear-algebra expressions into Eigen-backed C++ code with semantic checks and matrix-chain ordering optimization.

**Stack:** `C++` · `Eigen`

#### [TCP Server-Client Analysis](https://github.com/Vishal45718/TCP-server-client-analysis)
*Network systems & load benchmarking*

C++ socket server and client using JSON payloads, packet analysis, and throughput benchmarking across multi-client loads.

**Stack:** `C++` · `Sockets` · `JSON`

---

### Applied AI, Agents & ML

#### [ForestWatch_AI](https://github.com/Vishal45718/ForestWatch_AI)
*Geospatial satellite change detection*

Detects deforestation and land-cover shifts from multi-temporal Sentinel-2 imagery using ResNet-50/EuroSAT training and Global Forest Watch validation.

**Stack:** `Python` · `PyTorch` · `Sentinel-2` · `EuroSAT` · `Global Forest Watch`

#### [Multi-Agent Orchestrator System](https://github.com/Vishal45718/MultiAgentOrchestratorSystem)
*Agentic workflows & human-in-the-loop*

Production-oriented multi-agent orchestration system with LangGraph, FastAPI, Celery, PostgreSQL, ChromaDB, and human-in-the-loop checkpoints.

**Stack:** `Python` · `LangGraph` · `FastAPI` · `Celery` · `PostgreSQL` · `ChromaDB`

#### [Self-Healing RAG](https://github.com/Vishal45718/Self_Healing_RAG)
*Self-correcting retrieval & evaluation*

RAG pipeline using retrieval, generation, and a critic agent to catch hallucinations and retry or abstain when evidence is weak.

**Stack:** `Python` · `LangGraph` · `Vector DB` · `Sentence Transformers`

#### [Phoenix Multi-Agent Wildfire Rescue](https://github.com/Vishal45718/phoenix-multi-agent-wildfire-rescue)
*Autonomous swarm & RL coordination*

Multi-agent wildfire search and rescue simulation coordinating UAV swarms and ground vehicles with reinforcement learning and safety constraints.

**Stack:** `Python` · `Reinforcement Learning` · `Multi-Agent Systems`

#### [Grounded Multimodal AI Tutor](https://github.com/Vishal45718/grounded-multimodal-ai-tutor-dat)
*Timestamped lecture retrieval & learning memory*

Turns lecture videos into timestamped, version-aware audio and visual evidence with hybrid retrieval, grounded answers, and learner memory.

**Stack:** `Multimodal AI` · `Hybrid Retrieval` · `Web`

---

### Full-Stack, Data & Infrastructure

#### [seatlock](https://github.com/Vishal45718/seatlock)
*Concurrency-safe booking service*

FastAPI seat-locking backend with time-bound locks, secure reservations, and concurrency handling backed by PostgreSQL.

**Stack:** `Python` · `FastAPI` · `PostgreSQL`

#### [Vinara / Sonara](https://github.com/Vishal45718/Vinara)
*Music streaming & creator analytics*

Music streaming platform supporting artist uploads, adaptive audio streaming, playlists, discovery, and artist analytics.

**Stack:** `Python` · `Streaming & Media`

#### [Inventory Management System](https://github.com/Vishal45718/IMS_Full-Stack-Inventory-Management-System)
*Multi-branch full-stack operations*

Multi-branch inventory platform with REST APIs, JWT authentication, role-based access, and real-time stock tracking.

**Stack:** `Go` · `Gin` · `MySQL` · `Next.js`

#### [Scalable Recommendation System](https://github.com/Vishal45718/Scalable_Recommendation_System)
*Event-driven recommendation pipeline*

Real-time recommendation architecture combining Kafka ingestion, FAISS vector search, Redis caching, and PostgreSQL.

**Stack:** `FastAPI` · `Kafka` · `FAISS` · `Redis` · `PostgreSQL`

#### [Codebase Cartographer](https://github.com/Vishal45718/Codebase_Cartographer)
*Repository structure & complexity mapper*

Turns GitHub repositories into interactive visual maps of project structure, dependencies, and complexity.

**Stack:** `TypeScript` · `Repo Analysis`

---

### More Builds & Experiments

- **AI & ML:** [Image Captioning Model](https://github.com/Vishal45718/Image_Captioning_Model-) (`TensorFlow/Keras` CNN + LSTM on Flickr8k), [AI-Powered Chatbot](https://github.com/Vishal45718/AI_powered_chatbot) (Agentic RAG), [Algo Check](https://github.com/Vishal45718/Algo_check) (AI CS concept & complexity analyzer), [Regret Radar](https://github.com/Vishal45718/Regret_radar) (AI decision-path simulator)
- **Systems & Tools:** [Plagiarism Detection](https://github.com/Vishal45718/Plagarism_detection) (`C++17` + web UI fingerprinting), [Mini Browser](https://github.com/Vishal45718/Mini_Browser) (Python HTTP fetch, HTML tokenizer, terminal renderer), [PaperView](https://github.com/Vishal45718/PDF_Viewer_) (`Python`, `PySide6`, `PyMuPDF` desktop PDF tool), [Collaborative Editor](https://github.com/Vishal45718/collaborative-editor) (real-time collaborative IDE)
- **Algorithms & Practice:** [DSA](https://github.com/Vishal45718/DSA), [CSES](https://github.com/Vishal45718/CSES), and [NeetCode Submissions](https://github.com/Vishal45718/neetcode-submissions) (`C++`)

---

## `03 / certificates`

- [Critical Thinking in the AI Era — HP LIFE](./certificates/HP_Critical_Thinking_in_the_AI_Era.pdf)

---

## `04 / toolchain`

<div align="center">

**Languages**<br/>
![C++](https://img.shields.io/badge/C%2B%2B-172033?style=flat-square&logo=cplusplus&logoColor=67E8A5)
![Python](https://img.shields.io/badge/Python-172033?style=flat-square&logo=python&logoColor=67E8A5)
![Go](https://img.shields.io/badge/Go-172033?style=flat-square&logo=go&logoColor=67E8A5)
![TypeScript](https://img.shields.io/badge/TypeScript-172033?style=flat-square&logo=typescript&logoColor=67E8A5)
![SQL](https://img.shields.io/badge/SQL-172033?style=flat-square&logo=mysql&logoColor=67E8A5)

**Systems and infrastructure**<br/>
![Linux](https://img.shields.io/badge/Linux-172033?style=flat-square&logo=linux&logoColor=67E8A5)
![Docker](https://img.shields.io/badge/Docker-172033?style=flat-square&logo=docker&logoColor=67E8A5)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-172033?style=flat-square&logo=postgresql&logoColor=67E8A5)
![Redis](https://img.shields.io/badge/Redis-172033?style=flat-square&logo=redis&logoColor=67E8A5)

**Machine learning and AI**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-172033?style=flat-square&logo=pytorch&logoColor=67E8A5)

</div>

---

## `05 / elsewhere`

<div align="center">

<a href="https://leetcode.com/u/3AsYkdWOgC/">
  <img src="https://img.shields.io/badge/LeetCode-profile-172033?style=flat-square&logo=leetcode&logoColor=67E8A5" alt="LeetCode Profile"/>
</a>
<a href="https://linkedin.com/in/Vishal-V-ab8a2131b/">
  <img src="https://img.shields.io/badge/LinkedIn-connect-172033?style=flat-square&labelColor=172033" alt="Connect on LinkedIn"/>
</a>
<a href="mailto:vv14022006@gmail.com">
  <img src="https://img.shields.io/badge/Email-say_hello-172033?style=flat-square&labelColor=172033" alt="Email Vishal"/>
</a>

<br/><br/>

<a href="mailto:vv14022006@gmail.com">
  <img src="./assets/contact-cat.png" width="200" alt="A surprised ginger cat holding a telephone handset"/>
</a>

<sub><strong>Operator standing by.</strong> Happy to talk systems, infrastructure, compilers, and applied AI.</sub>

</div>

---

<div align="center">

<a href="https://github.com/Vishal45718">
  <img src="./assets/cat_1.png" width="200" alt="A curious cat looking into the camera"/>
</a>

<sub><code>exit 0</code> · Thanks for visiting my corner of GitHub.</sub>

<sub><code>principle.txt</code> · I prefer understanding why a system behaves the way it does, not just making it run.</sub>

</div>
