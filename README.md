<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Miguel Ángel Calambas Vivas — Backend Systems & Local LLM Engineering" src="./assets/banner-dark.svg" width="100%">
</picture>

Final-year Systems Engineering student at Universidad del Cauca (Colombia), focused on **backend systems** and **local LLM engineering**.

I care about how systems behave under real constraints—whether that means wiring event-driven backends, isolating multitenant services, or figuring out how to get reliable **RAG + MCP + agent** performance out of a single local GPU. Everything listed below reflects code I actually wrote, contributed to, or researched—no padded buzzwords.

---

## Selected Work

### Local LLM Optimization — B.S. Thesis (OVSP, 2026 · In Progress)
*Research & Prototype · Python, RAG, MCP, Local GPU Inference, LaTeX*
- Conducted a systematic scoping review on LLM optimization strategies (2023–2026), screening **2,277 records** across IEEE, WoS, ScienceDirect, and arXiv down to **46 primary studies** with critical quality appraisal (English manuscript written in LaTeX, targeting *Artificial Intelligence Review*).
- Iteratively designing and prototyping an optimization framework for a local **RAG + MCP + agent** system targeting an NVIDIA RTX 4500 GPU (10–15 concurrent users), balancing response quality with hardware limits.

### [proyecto-microservicios](https://github.com/maxskaink/proyecto-microservicios) — Multitenant Microservices Platform
*Own project · Go, RabbitMQ, PostgreSQL, Docker Compose*
- Modular backend platform (users, products, tenants, shipping) built around tenant isolation (`X-Tenant-ID`), asynchronous messaging with RabbitMQ, and containerized local orchestration.

### [FatigueMonitorIoT](https://github.com/santiago1scan/FatigueMonitorIoT) — Edge Computer Vision on Raspberry Pi
*Collaborator (22 commits) · Python, Computer Vision, MQTT, REST/WebSockets, Docker Compose*
- Real-time biomechanical monitoring node running locally on Raspberry Pi without cloud dependency.
- Worked on fatigue and biomechanical failure detection, landmark processing, and adjustments to the isolated hardware/video layer.

### [PriceTracker](https://github.com/Crownyny/PriceTracker) — Event-Driven Scraping & API Integration
*Collaborator (5 commits) · Python, Spring Boot, RabbitMQ, MongoDB, PostgreSQL*
- Distributed price-tracking system connecting Python scraping/normalization services with a Spring Boot API.
- Implemented the initial RabbitMQ/MongoDB scraper, search tracking, architecture documentation, and decoupled the normalizer from MongoDB.

**Also built:** [SERA](https://github.com/maxskaink/proyecto-software3) (academic distributed system in Spring Boot, Angular, PostgreSQL & Firebase Auth) · [VIVA SEGURA](https://github.com/maxskaink/mujerVive) (built in 33h at Hackathon TalentoTECH Popayán — 3rd place overall out of 11 teams & Virtual Winner).

---

## Tech Stack

### What I build with
- **Languages & Backend:** Go, Python, Java (Spring Boot), Node.js (Express), SQL
- **AI & LLM Systems:** RAG, MCP, LangGraph, vector search, local GPU inference workflows
- **Data & Messaging:** PostgreSQL, MongoDB, RabbitMQ
- **Infrastructure & Workflow:** Docker, Docker Compose, Linux, Git, GitHub Actions

### Secondary & Foundations
*Working knowledge or structured coursework—not claiming production mastery.*
- **Frontend:** TypeScript, React, Angular
- **Cloud & Networking:** AWS Academy Cloud Foundations, Cisco CCNA (Intro & Switching/Routing/Wireless)

---

## Background & Contact

- **Education:** B.S. in Systems Engineering, Universidad del Cauca (10th semester, expected early 2027) · English C1
- **Open to:** Backend or AI/LLM Engineering internships and junior roles (Remote / Colombia)
- **Reach me:** [LinkedIn](https://www.linkedin.com/in/miguel-angel-calambas-vivas-3798b9182/) · [calambasvivas11@gmail.com](mailto:calambasvivas11@gmail.com)
