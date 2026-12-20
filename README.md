<div align="center">

# Shane Lester

**AI Agents · Machine Learning · Distributed Systems**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fshane--l-0A66C2)](https://www.linkedin.com/in/shane-l)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)

</div>

Hands-on builds in three areas: **LLM agent systems** (orchestration, evaluation gates and corrective retrieval), **applied machine learning** (computer vision, classification and unsupervised segmentation), and **distributed systems and data engineering** (fault-tolerant MapReduce, a replicated key-value store and semantic search at Spark scale). Each repo opens with the problem, the design and the measured result.

**About me:** I lead a product and analytics team and the codebase behind it, a suite of analytical products, apps and dashboards the business relies on to understand its own economics. More of that work now runs through AI products grounded in statistical modeling and traceable back to the source data. This is where I build the pieces myself.

## Projects

### AI agents and LLM systems

| Project | What it does |
|---|---|
| [Multi-Agent Orchestrator](https://github.com/Shane-Lester100/multi-agent-orchestrator) | A lightweight orchestration layer for LLM agents: deterministic control flow, typed shared state, validate-and-retry guards and parallel steps, run end to end on a quoting and inventory workflow. |
| [Corrective RAG Agent](https://github.com/Shane-Lester100/corrective-rag-agent) | Relevance-gated retrieval: an LLM judge decides whether retrieved context can answer the question before the agent uses it, with web search as the fallback. |
| [Eval-Gated Agent](https://github.com/Shane-Lester100/eval-gated-agent) | An evaluation harness that gates an agent's output: seven checks, five in code and two LLM judges, drive a revision loop until every check passes. |

### Machine learning

| Project | What it does |
|---|---|
| [Computer vision: build vs. buy](https://github.com/Shane-Lester100/cv-build-vs-buy) | Three PyTorch models on CIFAR-10. My custom CNN reached 69.6% against a 70% vendor benchmark, and a pretrained ResNet-18 reached 85.9%. |
| [Finding Donors: income classifier](https://github.com/Shane-Lester100/finding-donors-classifier) | Predicts who earns over $50K from 1994 Census data. A tuned decision tree reaches 85.5% accuracy against a 75.2% majority-class baseline. |
| [Customer segmentation](https://github.com/Shane-Lester100/customer-segmentation-pipeline) | PCA and k-means on demographic data for about 890,000 people, to find which population segments a mail-order company's customers over-index on. |

### Systems and data engineering

| Project | What it does |
|---|---|
| [Fault-tolerant MapReduce in Go](https://github.com/Shane-Lester100/Micro-Map-Reduce) | A MapReduce master that finishes the job correctly while workers keep crashing, with liveness checks, output checks and re-queued work. |
| [Redis-style key-value store with failover](https://github.com/Shane-Lester100/Redis-Like-Key-Value-Database-Clone) | A key-value store in Go with primary-backup failover, tested against 21 failure scenarios. |
| [Automated Archive Search](https://github.com/Shane-Lester100/Automated-Archive-Search) | Semantic term search at Spark scale: TF-IDF word vectors and cosine similarity surface the terms most associated with any query across a large text archive. |
| [Six Degrees: graph-based recommendations](https://github.com/Shane-Lester100/Six-Degrees-Of-Separation) | A professional network modeled as a Neo4j property graph, backed by MongoDB, that recommends introductions from shared skills and interests. |
| [Software-defined routing for ad hoc networks](https://github.com/Shane-Lester100/Software-Defined-Networking-Controller-for-Ad-Hoc-Networks-Simulation) | A routing simulator with a Python engine, Django API and React dashboard, plus an accompanying research paper. |

### Early projects

| Project | What it does |
|---|---|
| [Predicting marital status from health records](https://github.com/Shane-Lester100/Predicting-Marital-Status-Machine-Learning) | A full classification workflow on 29,000 patient records, confirmed on a held-out validation split: 86.3% accuracy against a 74.3% baseline. |
| [Research harness (prev. Virtual Intern)](https://github.com/Shane-Lester100/virtual-intern-research-harness) | A 2018 research bot: site-scoped search, page checks and a MySQL store around a placeholder analysis step. |
