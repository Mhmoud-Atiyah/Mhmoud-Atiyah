# Mhmoud E. Atiyah

**DevOps Engineer · Site Reliability Engineer · Backend Engineer**

Based in Egypt | Open to engineering opportunities

I work on Linux infrastructure, deployment automation, production reliability and backend systems. I enjoy connecting software development with the infrastructure that makes applications reliable and maintainable.

[LinkedIn](https://www.linkedin.com/in/mhmoudatiyah/) · [Email](mailto:mhmoudebrahiematiyah@gmail.com) · [Riwaq](https://www.theriwaq.com/)

## Professional experience

**Site Reliability Engineer — FleetXPro, Soft Drive Network (SDN)**  
September 2023 – August 2026

- Supported production services for a fleet optimization platform serving 100+ concurrent drivers, including real-time tracking and dispatch.
- Worked with Jenkins, GitLab CI/CD, Terraform and Ansible on deployment and infrastructure automation.
- Used Prometheus, Grafana and ELK for monitoring, alerting and production troubleshooting.
- Supported Linux-based backend services, PostgreSQL/PostGIS query optimization, caching and load balancing.
- Contributed to incident response, root cause analysis and service reliability improvements.

## Technical toolkit

| Area | Technologies |
| --- | --- |
| CI/CD & infrastructure as code | Jenkins, GitLab CI/CD, GitHub Actions, Terraform, Ansible, Git |
| Cloud & containers | AWS EC2, S3, Docker, Docker Compose |
| Linux & networking | Ubuntu, Red Hat Linux, Bash, systemd, TCP/IP, DNS, NGINX, HAProxy |
| Observability | Prometheus, Grafana, ELK |
| Backend & real-time systems | Node.js, Express, JavaScript, Python, Socket.IO, REST APIs |
| Databases & storage | PostgreSQL, PostGIS, Redis, Cassandra, MinIO |
| Application development | Kotlin, Jetpack Compose, C++ |

Additional familiarity: Kubernetes, Google Cloud, Azure and virtualization.

## Featured project — Riwaq

<p><img src="./riwaq_wordmark_logo.png" alt="Riwaq" width="96"/></p>

[Riwaq](https://www.theriwaq.com/) is a collaborative platform in development focused on local education and knowledge communities in Egypt. Its direction connects students, teachers, libraries, bookstores and educational service providers through local discovery, community spaces, communication and commerce.

### Engineering contributions

- Developed a containerized backend with separate API, real-time communication and background worker services.
- Configured AWS EC2 deployment, NGINX reverse proxy, TLS and Cloudflare DNS.
- Built parallel Jenkins build and deployment workflows for API, socket and worker services using GitHub Container Registry.
- Designed PostgreSQL/PostGIS data models and Redis-backed caching and service coordination.
- Worked on native Android development with Kotlin and Jetpack Compose.

### Architecture

```mermaid
flowchart TD
    C[Android / Web clients] --> N[NGINX]
    N --> A[Node.js API]
    N --> S[Socket.IO service]
    A --> P[(PostgreSQL / PostGIS)]
    A --> R[(Redis)]
    S --> R
    W[Background workers] --> R
    W --> P
    A --> O[MinIO / S3-compatible storage]
```

The platform is under active development; implementation and production readiness are distinct milestones.

## Engineering interests

- Production reliability, observability and incident response
- Infrastructure automation and continuous delivery
- Distributed systems, asynchronous processing and real-time communication
- Database performance and geospatial systems
- Computer networking and operating systems

## Connect

- [LinkedIn](https://www.linkedin.com/in/mhmoudatiyah/)
- [Email](mailto:mhmoudebrahiematiyah@gmail.com)
- [Riwaq](https://www.theriwaq.com/)
- [X](https://twitter.com/Ebnattia)
