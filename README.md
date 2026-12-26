# Amodh Dhakal

**Software Engineer | Systems Programming | Backend Engineering**

Building performant software, distributed systems, and developer tools. Interested in C++, database internals, algorithms, and scalable backend architecture.

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:amodhakal@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/amodhakal)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://amodhakal.tech)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/amodhakal)

---

## ⚡ Featured Projects

### [HNSW.cpp](https://github.com/amodhakal/hnsw.cpp)

**High-performance approximate nearest-neighbor search engine**

[![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://isocpp.org/)
![SIMD](https://img.shields.io/badge/SIMD-Optimization-6A5ACD?style=flat-square)
![ARM NEON](https://img.shields.io/badge/ARM-NEON-0091BD?style=flat-square&logo=arm&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

[![Repository](https://img.shields.io/badge/VIEW_REPOSITORY-181717?style=flat-square&logo=github)](https://github.com/amodhakal/hnsw.cpp)

- Built an HNSW vector search engine from scratch, achieving **1.4× FAISS and 3.1× hnswlib query throughput** at 97% recall@10 on 1M 128-dimensional vectors.
- Achieved **32% lower memory usage** compared to the benchmarked alternatives.
- Identified and fixed a graph-construction flaw that capped recall at 77%, raising it to 99%.
- Improved query throughput by **2.4×** through ARM NEON SIMD vectorization.
- Developed a reproducible benchmarking harness for recall, throughput, and tail latency.

---

### [PolicyManager](https://github.com/amodhakal/PolicyManager)

**Scalable insurance policy administration platform**

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

[![Repository](https://img.shields.io/badge/VIEW_REPOSITORY-181717?style=flat-square&logo=github)](https://github.com/amodhakal/PolicyManager)

- Built an insurance policy administration platform sustaining **13,600+ requests/sec** in load testing.
- Implemented asynchronous processing with RabbitMQ, including crash recovery, bounded exponential backoff, and dead-letter handling.
- Protected policyholder data using AES-GCM encryption and verified encrypted-data migrations before deployment.
- Implemented JWT authorization, API rate limiting, and distributed tracing with OpenTelemetry.
- Deployed on Azure with Kubernetes, achieving zero failed requests during rolling deployments.

---

### [QuadroURL](https://github.com/amodhakal/quadrourl)

**Distributed URL shortener with analytics and semantic search**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)

[![Repository](https://img.shields.io/badge/VIEW_REPOSITORY-181717?style=flat-square&logo=github)](https://github.com/amodhakal/quadrourl)

- Built a distributed URL shortener handling **12,400+ requests/sec at 200ms p95 latency** in Locust load tests.
- Reduced p95 latency by **96%** through connection pooling, database indexing, and Redis caching.
- Implemented asynchronous analytics processing with Kafka.
- Prevented cache stampedes using single-flight requests, early refresh, and negative caching.
- Added semantic search and RAG-powered Q&A using pgvector and LLM-generated embeddings.
- Automated AWS infrastructure provisioning with Terraform and implemented Prometheus/Grafana monitoring.

---

### [Linterra](https://github.com/amodhakal/linterra)

**Procedurally generated 3D voxel game**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?style=flat-square&logo=opengl&logoColor=white)
![GLSL](https://img.shields.io/badge/GLSL-5686A5?style=flat-square)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

[![Repository](https://img.shields.io/badge/VIEW_REPOSITORY-181717?style=flat-square&logo=github)](https://github.com/amodhakal/linterra)

- Developed an infinite procedurally generated voxel world using C++ and OpenGL.
- Sustained **60+ FPS across 64 chunks** with custom GLSL shaders and 7× vertex data compression.
- Parallelized chunk generation and meshing with a persistent worker thread pool.
- Used thread-safe queues and RAII to manage concurrent operations and resources safely.

---

### [Medilin](https://github.com/amodhakal/Medilin)

**Multilingual AI-powered medical intake platform**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

[![Repository](https://img.shields.io/badge/VIEW_REPOSITORY-181717?style=flat-square&logo=github)](https://github.com/amodhakal/Medilin)

- Led engineering on a 3-person team during a 24-hour hackathon.
- Built real-time, two-way multilingual voice conversations using Gemini, ElevenLabs, and WebSockets.
- Implemented AES-256 patient-record encryption and tamper-evident SHA-256 hash-chained audit logs.
- Added exponential backoff, jitter, and dead-letter handling for failed AI-to-hospital requests.
- 🏆 **3rd Place — SolHacks 2026**

---

## 🔧 Open Source Contributions

### [MariaDB Server](https://github.com/MariaDB/server)

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

Contributing bug fixes and regression tests to MariaDB's database engine through maintainer-reviewed pull requests.

- Fixed INSERT/REPLACE error-path cleanup by resetting session state on early returns.
- Fixed unexpected progress output from `REPAIR TABLE` in the command-line client and added regression coverage.
- Added an InnoDB CHECK constraint and regression test to prevent assertion failures involving reserved values.

**Merged contributions:**

[![MDEV-38349](https://img.shields.io/badge/MDEV--38349-MERGED-2EA44F?style=flat-square&logo=github)](https://github.com/MariaDB/server/pull/4715)
[![MDEV-38922](https://img.shields.io/badge/MDEV--38922-MERGED-2EA44F?style=flat-square&logo=github)](https://github.com/MariaDB/server/pull/4710)

---

## 💻 Experience

### Software Developer — Game2Learn Lab

`Jan. 2025 – Apr. 2025` · Raleigh, NC

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Babylon.js](https://img.shields.io/badge/Babylon.js-BB464B?style=flat-square&logo=babylondotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

- Developed Vue.js interfaces and healthcare simulation workflows on a 5-person Agile team.
- Built hospital navigation, EHR workflows, patient-monitor interfaces, and note-taking functionality based on clinical educator feedback.
- Reduced Vite build time by **78%, from approximately 127 seconds to 28 seconds**, through manual bundle splitting and dependency pre-bundling.
- Established automated testing and GitHub Actions CI checks, achieving **85%+ code coverage** with Vitest.

---

## 🎓 Education

**North Carolina State University** · Raleigh, NC

B.S. in Computer Science · May 2025

Relevant coursework: Data Structures & Algorithms, Operating Systems, Software Engineering, Network Security, Computer Graphics, C and Software Tools.

---

## 🛠️ Technical Skills

### Languages

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![GLSL](https://img.shields.io/badge/GLSL-5686A5?style=flat-square)

### Backend & Frameworks

![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Entity Framework](https://img.shields.io/badge/Entity_Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-009688?style=flat-square)

### Frontend

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)

### Databases & Messaging

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

### Cloud & DevOps

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

### Testing & Observability

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)
![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Locust](https://img.shields.io/badge/Locust-00A98F?style=flat-square)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)

---

[![GitHub](https://img.shields.io/badge/GitHub-amodhakal-181717?style=flat-square&logo=github)](https://github.com/amodhakal)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/amodhakal)
[![Website](https://img.shields.io/badge/Website-amodhakal.tech-000000?style=flat-square&logo=googlechrome)](https://amodhakal.tech)
