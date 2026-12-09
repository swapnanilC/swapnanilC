<!-- GitHub profile README | swapnanilC/swapnanilC -->
<div align="center">

<img width="100%" alt="Swapnanil Chakraborty" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0D1117,50:164E63,100:0891B2&text=Swapnanil%20Chakraborty&fontColor=FFFFFF&fontSize=40&fontAlignY=40&desc=Backend%20Engineering%20%7C%20Distributed%20Systems%20%7C%20Generative%20AI&descSize=15&descAlignY=62" />

<a href="https://github.com/swapnanilC"><img alt="Java Backend Developer | Spring Boot | Microservices | GenAI" src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=22D3EE&center=true&vCenter=true&width=650&lines=Java+%26+Spring+Boot+Developer;Microservices+%26+Event-Driven+Systems;Building+RAG-Powered+Applications;From+Business+Logic+to+Cloud+Deployment" /></a>

**Software Engineering Student · Backend Developer · Generative AI Enthusiast**

I build software around real business problems, with a focus on reliable APIs, data integrity, service communication and intelligent applications.

[![Explore repositories](https://img.shields.io/badge/Explore-Repositories-0891B2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/swapnanilC?tab=repositories)
[![GitHub](https://img.shields.io/badge/Follow-@swapnanilC-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/swapnanilC)

</div>

## About me

I am a software engineering student focused on **Java backend development, distributed systems and applied Generative AI**. My projects explore the engineering decisions behind software: how to prevent conflicting database updates, model business workflows, coordinate services through events and retrieve useful context for language models.

- **Backend:** Java 21, Spring Boot, REST APIs, Spring Security, JPA and PostgreSQL.
- **Distributed systems:** Microservices, API gateways, Kafka, OpenFeign and database-per-service architecture.
- **Applied AI:** Retrieval-Augmented Generation (RAG), embeddings, semantic search and long-term memory.
- **Software delivery:** Docker, Docker Compose and Maven; currently working toward automated deployment with GitHub Actions and AWS EC2.
- **Engineering interests:** System design, design patterns, transactions, concurrency, reliability and maintainability.

## Featured engineering projects

### 01 / [Hotel Booking App](https://github.com/swapnanilC/Hotel-Booking-App)

![Backend](https://img.shields.io/badge/Architecture-Modular%20Monolith-164E63?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-Configured-2496ED?style=flat-square&logo=docker&logoColor=white) ![Deployment](https://img.shields.io/badge/Cloud%20CI%2FCD-Planned-F59E0B?style=flat-square)

An Airbnb-inspired hotel reservation backend that brings together hotel discovery, room inventory, guest management, host onboarding, booking, payments and refunds.

**Engineering highlights**
- 39 REST API endpoints documented in the project README, with JWT authentication and role-based authorization.
- Transactional room reservations with pessimistic database locking to manage concurrent bookings.
- Dynamic room pricing using Strategy and Decorator design patterns, occupancy, urgency and surge rules.
- Stripe Checkout, signed webhooks, refund idempotency and inventory restoration.
- Versioned database migrations, Swagger documentation and multi-stage Docker builds.

**Stack:** Java 21 · Spring Boot · Spring Security · PostgreSQL · JPA/Hibernate · Flyway · Stripe · Maven · Docker

**Next milestone:** AWS EC2 deployment with an automated GitHub Actions pipeline, image registry and health checks.

[Repository and architecture →](https://github.com/swapnanilC/Hotel-Booking-App)

### 02 / [Social Media Microservices](https://github.com/swapnanilC/Social-media-microservices)

![Architecture](https://img.shields.io/badge/Architecture-Microservices-164E63?style=flat-square) ![Kafka](https://img.shields.io/badge/Communication-Event%20Driven-231F20?style=flat-square&logo=apachekafka)

A distributed social networking backend with six application services: API Gateway, User, Posts, Connection, Uploader and Notification.

**Engineering highlights**
- Spring Cloud Gateway as a single entry point; OpenFeign for synchronous service communication.
- Kafka-based asynchronous events for user creation, connections, posts and likes.
- Database-per-service architecture using PostgreSQL and Neo4j for graph relationships.
- Docker Compose orchestration, Jib image builds and Kubernetes deployment manifests.
- Debugging of Kafka consumer coordination, Feign configuration and Neo4j database setup.

**Stack:** Java 21 · Spring Boot · Spring Cloud Gateway · OpenFeign · Kafka · PostgreSQL · Neo4j · Docker · Jib · Kubernetes

[Repository and service architecture →](https://github.com/swapnanilC/Social-media-microservices)

### 03 / [Talk To Past Self](https://github.com/swapnanilC/Talk-To-Past-Self)

![GenAI](https://img.shields.io/badge/AI-RAG-7C3AED?style=flat-square) ![Vector Search](https://img.shields.io/badge/Retrieval-Semantic%20Search-0891B2?style=flat-square)

A Generative AI memory assistant that retrieves relevant past conversations, goals, preferences and decisions to produce context-aware responses.

**Engineering highlights**
- Separate retrieval paths for historical conversations and extracted long-term memories.
- Semantic similarity search using vector embeddings and PostgreSQL with pgvector.
- Context construction and response generation using Google Gemini and LangChain4j.
- REST-based backend with persistent conversation storage.

**Stack:** Java 21 · Spring Boot · LangChain4j · Google Gemini · PostgreSQL · pgvector · JPA · JdbcTemplate

[Repository and RAG architecture →](https://github.com/swapnanilC/Talk-To-Past-Self)

### 04 / [Arogya Jal](https://github.com/swapnanilC/Arogya-Jal)

![IoT](https://img.shields.io/badge/Domain-IoT%20%26%20Public%20Health-0F766E?style=flat-square)

An IoT-enabled water-quality monitoring platform with ESP32 pH sensor ingestion, ASHA worker reporting, backend Water Quality Index calculations and hierarchical dashboards from booth to municipality.

**Stack:** React · TypeScript · Node.js · Express · Supabase · PostgreSQL · ESP32

[Repository →](https://github.com/swapnanilC/Arogya-Jal)

## More projects

| Project | What it explores | Technologies |
| :--- | :--- | :--- |
| [PDF AI Chatbot](https://github.com/swapnanilC/MY-CHAT-BOT) | Local, document-grounded question answering through RAG | Python, LangChain, FAISS, Ollama, Streamlit |
| [Movie Recommendation System](https://github.com/swapnanilC/Movie-Recommendation-System) | User-based collaborative filtering and Pearson correlation | Python, NumPy, Pandas, Matplotlib |
| [Churn Prediction](https://github.com/swapnanilC/CHURN-PREDICTION) | Predictive modeling for customer churn | Python, saved model and preprocessing artifacts |
| [COS THETA](https://github.com/swapnanilC/COS-THETA) | Responsive website for a music band | HTML, CSS, JavaScript |

## Technical toolkit

<table>
<tr><td><b>Languages</b></td><td><img alt="Java, Python, JavaScript, TypeScript" src="https://skillicons.dev/icons?i=java,py,js,ts" /></td></tr>
<tr><td><b>Backend &amp; APIs</b></td><td><img alt="Spring, Maven, Node.js, Express" src="https://skillicons.dev/icons?i=spring,maven,nodejs,express" /> <br/>Spring Security · JPA/Hibernate · OpenFeign · REST · JWT · Swagger</td></tr>
<tr><td><b>Data &amp; messaging</b></td><td><img alt="PostgreSQL, Kafka, Supabase" src="https://skillicons.dev/icons?i=postgres,kafka,supabase" /> <br/>Neo4j · pgvector · SQL · Flyway</td></tr>
<tr><td><b>AI &amp; machine learning</b></td><td>Google Gemini · LangChain4j · LangChain · RAG · FAISS · Ollama · NumPy · Pandas · Streamlit</td></tr>
<tr><td><b>Frontend</b></td><td><img alt="React, HTML, CSS, Tailwind" src="https://skillicons.dev/icons?i=react,html,css,tailwind" /></td></tr>
<tr><td><b>Development &amp; delivery</b></td><td><img alt="Docker, Git, GitHub, Postman, IntelliJ IDEA" src="https://skillicons.dev/icons?i=docker,git,github,postman,idea" /> <br/>Docker Compose · Jib · Kubernetes fundamentals</td></tr>
<tr><td><b>Currently exploring</b></td><td><img alt="AWS, GitHub Actions, Kubernetes" src="https://skillicons.dev/icons?i=aws,githubactions,kubernetes" /> <br/>Cloud deployment · CI/CD · Observability · Distributed system design</td></tr>
</table>

## Engineering concepts in practice

| Concept | Where I apply it |
| :--- | :--- |
| Strategy & Decorator patterns | Composable hotel pricing rules |
| Transactions & concurrency | Room inventory reservations and booking workflows |
| Idempotency & state management | Stripe refund attempts and booking lifecycle |
| Authentication & authorization | JWT, Spring Security and role-based API access |
| Event-driven architecture | Kafka-powered notifications and cross-service events |
| Database-per-service & graph modeling | Independent PostgreSQL services and Neo4j connections |
| Semantic retrieval & contextual generation | RAG, pgvector and long-term AI memory |
| Containerization & orchestration | Docker Compose, Jib and Kubernetes manifests |

## What I am building toward

```text
Reliable backend engineering
    ├── Clean architecture, design patterns and data integrity
    ├── Microservices, asynchronous messaging and system design
    ├── Cloud delivery, CI/CD, testing and observability
    └── Practical GenAI systems with retrieval and memory
```

My current goal is to take applications beyond local development by improving automated testing, deployment, monitoring and operational reliability.

## GitHub activity

<div align="center">

<img alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=swapnanilC&theme=github-dark-blue&hide_border=true" width="72%" />

<img alt="GitHub activity graph" src="https://github-readme-activity-graph.vercel.app/graph?username=swapnanilC&bg_color=0d1117&color=94a3b8&line=22d3ee&point=ffffff&area=true&hide_border=true" width="100%" />

</div>

## Let's connect

I'm interested in collaborating on backend engineering, distributed systems and practical AI applications, and open to conversations about software engineering opportunities.

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-swapnanilC-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/swapnanilC)

*Build with purpose. Understand the system. Keep improving it.*

<img width="100%" alt="Footer" src="https://capsule-render.vercel.app/api?type=waving&height=105&section=footer&color=0:0D1117,50:164E63,100:0891B2" />

</div>
