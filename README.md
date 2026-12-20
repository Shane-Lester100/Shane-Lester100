<div align="center">

# Shane Lester

**Data Analytics Director | Pricing & Billing Analytics | Data Quality & Reconciliation | AI Products**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fshane--l-0A66C2)](https://www.linkedin.com/in/shane-l)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)

</div>

I lead the product and analytics team our business relies on to understand its own economics. I also manage the codebase behind that work: a suite of analytical products, apps and dashboards that my team builds and runs. More and more of our knowledge now lives in the AI products we're building, grounded in statistical modeling and traceable back to the source data.

## Projects

### AI and machine learning

| Project | What it does |
|---|---|
| [Multi-agent quoting and inventory system](https://github.com/Shane-Lester100/multi-agent-quoting-system) | Three LLM agents, run by a Python orchestrator, turn free-text quote requests into priced quotes and booked sales, with schema and catalog validation and retries. |
| [Trip-planning agent that checks its own work](https://github.com/Shane-Lester100/trip-planning-agent-evals) | An LLM agent revises a trip plan against seven checks, five in code and two LLM judges, until it passes. |
| [Agentic RAG with a retrieval relevance judge](https://github.com/Shane-Lester100/agentic-rag-relevance-judge) | An agent that checks whether its retrieved documents can answer the question before using them, and falls back to web search when they can't (the corrective-RAG pattern). |
| [Computer vision: build vs. buy](https://github.com/Shane-Lester100/cv-build-vs-buy) | Three PyTorch models on CIFAR-10. My custom CNN reached 69.6% against a 70% vendor benchmark, and a pretrained ResNet-18 reached 85.9% once its setup was fixed. |
| [Finding Donors: income classifier](https://github.com/Shane-Lester100/finding-donors-classifier) | Predicts who earns over $50K from 1994 Census data. A tuned decision tree reaches 85.3% accuracy as submitted, and 85.5% after a small tuning fix, against a 75.2% majority-class baseline. |
| [Customer segmentation](https://github.com/Shane-Lester100/customer-segmentation-pipeline) | PCA and k-means on demographic data for about 890,000 people, to find which population segments a mail-order company's customers over-index on. |

### Systems and data engineering

| Project | What it does |
|---|---|
| [Fault-tolerant MapReduce in Go](https://github.com/Shane-Lester100/Micro-Map-Reduce) | A MapReduce master that finishes the job correctly while workers keep crashing, with liveness checks, output checks and re-queued work. |
| [Redis-style key-value store with failover](https://github.com/Shane-Lester100/Redis-Like-Key-Value-Database-Clone) | A key-value store in Go with primary-backup failover, tested against 21 failure scenarios. |
| [Automated Archive Search](https://github.com/Shane-Lester100/Automated-Archive-Search) | A PySpark TF-IDF pipeline that finds the terms most related to any search word across large text archives. |
| [Software-defined networking simulation](https://github.com/Shane-Lester100/Software-Defined-Networking-Controller-for-Ad-Hoc-Networks-Simulation) | Routing for ad hoc networks, with a Python engine, Django API, React dashboard and an accompanying paper. |
| [Six Degrees: a professional network graph](https://github.com/Shane-Lester100/Six-Degrees-Of-Separation) | A Python CLI that loads people, skills and organizations into Neo4j and MongoDB and recommends who to meet. |

### Early projects

| Project | What it does |
|---|---|
| [Predicting marital status from health records](https://github.com/Shane-Lester100/Predicting-Marital-Status-Machine-Learning) | Logistic regression vs. random forest: 86.3% accuracy against a 74.3% baseline, plus a 2026 re-check of my own results. |
| [Research harness (prev. Virtual Intern)](https://github.com/Shane-Lester100/virtual-intern-research-harness) | A 2018 research bot: site-scoped search, page checks and a MySQL store around a placeholder analysis step. The harness, built before the model. |
