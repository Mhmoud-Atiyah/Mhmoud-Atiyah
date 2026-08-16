<!-- Compact logo -->

<p align="center">
  <img src="./riwaq_wordmark_logo.png" alt="Riwaq Logo" width="96"/>
</p>

# 👋 Hi, I'm Mhmoud E. Atiyah

**Software Engineer • Site Reliability Engineer • DevOps Engineer**

I build **scalable backend systems, cloud infrastructure, and production-ready applications**.

My interests include **distributed systems, backend engineering, SRE, DevOps, Linux, cloud infrastructure, performance optimization, observability, and building products from the ground up**.

[![GitHub followers](https://img.shields.io/github/followers/Mhmoud-Atiyah?label=Follow\&style=social)](https://github.com/Mhmoud-Atiyah)
![Profile Views](https://komarev.com/ghpvc/?username=Mhmoud-Atiyah)

---

## 🛠️ Tech Stack

### Languages & Application Development

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus\&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js\&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript\&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript\&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin\&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react\&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react\&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite\&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=next.js\&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?logo=express\&logoColor=61DAFB)

### Backend & Data

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql\&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-4169E1?logo=postgresql\&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb\&logoColor=white)
![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?logo=apache-cassandra\&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis\&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?logo=sqlite\&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?logo=graphql\&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?logo=openapiinitiative\&logoColor=white)

### Infrastructure & Cloud

![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux\&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker\&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes\&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform\&logoColor=white)
![AWS](https://custom-icon-badges.demolab.com/badge/AWS-FF9900.svg?logo=aws\&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?logo=google-cloud\&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?logo=nginx\&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E29?logo=minio\&logoColor=white)

### DevOps, CI/CD & Observability

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions\&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins\&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?logo=gitlab\&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus\&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana\&logoColor=white)
![ELK](https://img.shields.io/badge/ELK-005571?logo=elastic\&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?logo=k6\&logoColor=white)

---

# 🚀 Riwaq

## Community Commerce Platform

**Riwaq** is a community commerce platform designed to help people **buy, sell, rent, and donate** within their communities.

The platform brings together marketplace functionality, storefronts, communication, payments, delivery, and user trust into a single ecosystem.

🌐 **[Visit Riwaq](https://www.theriwaq.com/)**

### 🛍️ Commerce

* Buy and sell products
* Rent items
* Donate items
* Create and manage storefronts
* Discover products and sellers
* Manage orders and transactions

### 🚴 Delivery

Riwaq integrates delivery workflows through its rider ecosystem, connecting sellers, buyers, and riders while supporting real-time delivery coordination.

### 💬 Communication

Real-time communication allows users to communicate throughout the marketplace and delivery lifecycle.

### 🤝 Community & Trust

The platform is designed around community-driven commerce, allowing users to build reputation and trust through their interactions and transactions.

---

# 🏗️ Riwaq Architecture

Riwaq's backend is built as a **containerized Node.js platform** with dedicated services for APIs, real-time communication, background processing, data, storage, and infrastructure.

### Application Layer

* **API Service** — Node.js + Express
* **Socket Service** — Node.js + Socket.IO
* **Worker Service** — asynchronous/background processing

### Data Layer

* **PostgreSQL 17**
* **PostGIS** for geospatial data
* **Redis** for caching, queues, and real-time coordination
* **MinIO** for S3-compatible object storage

### Infrastructure Layer

* **Docker / Docker Compose**
* **NGINX** reverse proxy and TLS termination
* **AWS / Google Cloud**
* Linux-based environments
* Persistent Docker volumes
* Internal service networking

### Testing & Performance

* **Grafana k6** for load and performance testing
* Service dependency health/waiting during startup
* Separate development and testing environments

### Architecture Overview

```text
                    ┌─────────────────────┐
                    │       Clients       │
                    │  Android / Web      │
                    └──────────┬──────────┘
                               │
                         HTTPS / WSS
                               │
                    ┌──────────▼──────────┐
                    │        NGINX        │
                    │ Reverse Proxy / TLS │
                    └──────┬───────┬──────┘
                           │       │
                    ┌──────▼──┐ ┌──▼────────┐
                    │   API   │ │  Socket   │
                    │ Node.js │ │ Socket.IO │
                    └─────┬───┘ └────┬──────┘
                          │            │
                          ├──────┬─────┘
                          │      │
                    ┌─────▼──┐ ┌─▼────────┐
                    │Postgres│ │  Redis    │
                    │PostGIS │ │Cache/Queue│
                    └────────┘ └─────┬─────┘
                                     │
                               ┌─────▼─────┐
                               │  Workers  │
                               │ Node.js   │
                               └─────┬─────┘
                                     │
                               ┌─────▼─────┐
                               │   MinIO   │
                               │ S3 Storage│
                               └───────────┘
```

---

# 💻 Applications

### Mobile

**Kotlin + Jetpack Compose**

Native Android application with modern Android architecture and real-time communication.

### Web

**React + Vite**

A modern web application providing access to the Riwaq marketplace and platform services.

---

# ⚙️ Engineering Focus

I enjoy working on problems involving:

* ⚡ High-performance backend services
* 🔄 Distributed and asynchronous systems
* 🧵 Concurrency and real-time communication
* 🗄️ Database architecture and query optimization
* 📦 Object storage and media delivery
* 🌍 Geospatial and location-based systems
* 🚀 CI/CD and automated deployments
* ☁️ Cloud infrastructure
* 📈 Observability and production reliability
* 🛡️ Security and encrypted communication
* 🧪 Load testing and performance engineering
* 🐳 Containerized production environments

---

# 📊 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Mhmoud-Atiyah\&show_icons=true\&theme=tokyonight)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Mhmoud-Atiyah\&layout=compact\&theme=tokyonight)

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=Mhmoud-Atiyah\&theme=tokyonight)

---

# 📫 Connect With Me

* ✉️ **Email:** [mhmoudebrahiematiyah@gmail.com](mailto:mhmoudebrahiematiyah@gmail.com)
* 💻 **GitHub:** https://github.com/Mhmoud-Atiyah
* 🔗 **LinkedIn:** https://www.linkedin.com/in/mhmoudatiyah/
* 🐦 **X / Twitter:** https://twitter.com/Ebnattia
* 🌐 **Riwaq:** https://www.theriwaq.com/

---

### ⚡ Always Building

**Software Engineering • SRE • DevOps • Distributed Systems • Cloud Infrastructure • Product Development**

> Building reliable technology for the way people live, work, trade, and connect.
