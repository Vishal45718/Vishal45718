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

`distributed systems` · `backend infrastructure` · `compilers` · `applied AI`

<br/>

<a href="https://github.com/Vishal45718">
  <img src="./assets/profile-dashboard.svg" width="100%" alt="Terminal-style GitHub dashboard showing public repositories, stars, forks, and followers"/>
</a>

<sub><code>vishal@iith:~$ ./profile --snapshot</code> · public GitHub metrics · refreshed daily</sub>

</div>

---

## `01 / whoami`

I like working close to the metal and tracing problems across the stack, from compiler passes and concurrency primitives to distributed GPU training and production backends.

| | |
|:--|:--|
| **Currently building** | Distributed training fault diagnostics, transactional backends, and geospatial ML pipelines |
| **Engineering philosophy** | Small, testable components; explicit trade-offs; measurements over unbenchmarked claims of scale |

---

## `02 / selected-work`

### TrainPulse
*Research · Distributed training observability*

Co-developed a lightweight fault-localization pipeline for multi-node LLM training. Combines iteration-time change detection, component-level anomaly scores, and dependency-aware reasoning to pinpoint fail-slow behavior across training stages and hardware telemetry.

- **100% single-fault localization accuracy**
- **Under 1% runtime overhead**, compared with **2.18%** for the PyTorch profiler
- Evaluated on a **4-node cluster** fine-tuning **Llama 3 8B** across **PyTorch DDP**, **DeepSpeed**, and **Horovod**

**Stack:** `Python` · `PyTorch DDP` · `DeepSpeed` · `Distributed GPU systems`

> Under submission to ACM SIGMETRICS 2027. The research code is not public yet; contact me for details.

### [seatlock](https://github.com/Vishal45718/seatlock)
*Transactional backend & concurrency*

A concurrency-safe seat-locking REST service engineered around row-level locks (`SELECT ... FOR UPDATE`), partial unique indexes, lazy TTL expiration, Alembic schema migrations, and idempotent retry handling.

**Stack:** `Python` · `FastAPI` · `SQLAlchemy 2.0` · `psycopg v3` · `PostgreSQL 16`

### [LAOP Compiler](https://github.com/Vishal45718/LAOP-compiler)
*Compiler backend*

A domain-specific compiler for linear-algebra expressions featuring AST parsing, compile-time type and matrix-dimension validation, matrix-chain multiplication optimization, and Eigen-backed C++ code generation.

**Stack:** `C++17` · `Eigen`

### [ForestWatch_AI](https://github.com/Vishal45718/ForestWatch_AI)
*Geospatial change detection & validation*

An automated forest change-detection and benchmark validation pipeline combining EuroSAT-tuned classification, multi-temporal Sentinel-2 imagery from Microsoft Planetary Computer, and reference alignment against Global Forest Watch tree-cover-loss tiles.

**Stack:** `Python` · `PyTorch` · `Rasterio` · `Sentinel-2` · `Global Forest Watch`

### [Self-Healing RAG](https://github.com/Vishal45718/Self_Healing_RAG)
*Agentic retrieval & evaluation*

A self-correcting retrieval pipeline with cyclic graph routing, query reformulation, grounded retry, abstention on weak evidence, and an automated evaluation harness verified with `pytest`.

**Stack:** `Python` · `LangGraph` · `ChromaDB` · `Sentence Transformers`

### [Inventory Management System](https://github.com/Vishal45718/IMS_Full-Stack-Inventory-Management-System)
*Full-stack web application*

A multi-branch inventory platform built with REST APIs, JWT authentication, role-based access control, and relational database constraints, triggers, and stored functions for stock and order tracking.

**Stack:** `Go` · `Gin` · `MySQL` · `Next.js`

---

## `03 / toolchain`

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

## `04 / elsewhere`

**Problem solving:** 500+ DSA problems solved across competitive coding platforms

<div align="center">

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
