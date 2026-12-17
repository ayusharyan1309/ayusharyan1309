<img src="assets/banner.png" alt="Ayush Aryan: Java backend and GenAI engineer" width="100%">

# Ayush Aryan

**Java backend engineer who also ships GenAI.** I build Spring Boot microservices and Kafka/Redis pipelines that run in production, and the LLM features (RAG, AI agents) that sit on top of them.

Software Engineer at [Visionify](https://www.visionify.ai/) · Hyderabad, India · open to Java backend and GenAI roles, happy to relocate anywhere in India

[**Portfolio + live RAG assistant**](https://ayush-aryan1309-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ayusharyan1309/) · [Email](mailto:ayusharyan1309@gmail.com)

---

### In production

- **Visionify:** I own the Java/Spring Boot alerting service that turns computer-vision detections into safety alerts on Email, Microsoft Teams and WhatsApp: **10K+ events a day at sub-150 ms end-to-end latency**, with idempotent sends and fault-tolerant routing. I also lead PalletVision end to end: multi-tenant Spring Boot APIs on PostgreSQL, the CV model and the frontend.
- **LTXGO** ([ltxgo.com](https://ltxgo.com)): core backend of a live B2B ride-hailing and fleet platform on Java 21 / Spring Boot 3.4.
  - Race-safe dispatch with pessimistic and optimistic (`@Version`) locking, proven by concurrency tests where exactly one driver wins each offer.
  - Payments engine with a pluggable provider SPI (Razorpay, PhonePe, Cashfree, PayU, Stripe); WebSocket/FCM live updates; 12 scheduled jobs.
  - Migrated Java 8 / Spring Boot 2.2 to Java 21 / Spring Boot 3.4: jar 130 MB → 97 MB, dependencies 267 → 170. **1,900+ JUnit/Mockito tests** run in CI on every merge.
- **EventStrat:** Spring Boot payment microservices for a global event-CRM platform with **100K+ concurrent users**, plus a fault-tolerant Kafka ingestion pipeline handling 2K+ files of 50K+ rows per batch.

### GenAI projects

| Project | What it does | Built with |
| --- | --- | --- |
| [**OptiQuery**](https://github.com/ayusharyan1309/Database-Administrator-AI-Agent) | AI database-administrator agent. Ranks Postgres queries by total time burned, asks an LLM what is wrong, and proposes a fix with the evidence (execution plans, schema) attached so engineers can check it. | Java, Spring Boot, PostgreSQL, LLMs |
| [**RAG assistant**](https://github.com/ayusharyan1309/portfolio) | Answers recruiters' questions about my work: Workers AI embeddings, top-5 cosine retrieval, LLM answers streamed over SSE, swappable providers. [Try it live.](https://ayush-aryan1309-portfolio.vercel.app) | TypeScript, Cloudflare Workers, Groq / OpenAI / Gemini |
| **JD Resume Tailor** | Chrome extension that extracts a job description, scores the resume match and uses an LLM to tailor the resume, with LaTeX export. | React, OpenAI / Gemini |
| [**MedTrendz**](https://github.com/ayusharyan1309/MedTrendz-An-Ai-Medical-Help-App) | Play Store app that reads lab values from medical reports with GPT-4o-mini OCR and plots trends, plus medicine reminders. | Flutter, GPT-4o-mini |

### Backend projects

| Project | What it does | Built with |
| --- | --- | --- |
| [**Microservice Shop**](https://github.com/ayusharyan1309/MicroServices-ECommerce-APP) | Six Spring Boot services behind Spring Cloud Gateway, with Keycloak OAuth2, Kafka events, Zipkin tracing and Prometheus/Grafana. | Java, Spring Cloud, Kafka, Keycloak, PostgreSQL, MongoDB |
| [**Real-time chat backend**](https://github.com/ayusharyan1309/chat-app-backend) | WebSocket (STOMP) messaging, Kafka events, Firebase auth, Liquibase migrations and S3 media. | Java 17, Spring Boot 3.5, MySQL |
| [**Wellness platform backend**](https://github.com/ayusharyan1309/Wellness-App-Backend) | Appointment booking where Redis slot management cut scheduling latency ~40% and ended double-booking; Kafka notifications, JWT auth. | Spring Boot, Redis, Kafka, Docker |

### Stack

**Backend:** Java (8 → 21) · Spring Boot · Spring Cloud · Microservices · REST · gRPC · WebSockets · Hibernate/JPA · Multithreading and concurrency  
**Messaging and data:** Apache Kafka · Redis · MySQL · PostgreSQL · MongoDB · Elasticsearch  
**GenAI:** RAG · LLM APIs (OpenAI, Gemini, Groq) · LangChain4j · LangChain · embeddings and vector search  
**Cloud and DevOps:** AWS (EC2, S3) · Docker · Jenkins CI/CD · Prometheus · Grafana  
**Testing:** JUnit 5 · Mockito · concurrency tests  
**Also:** Python · TypeScript · React · Flutter

---

Hiring for Java backend or GenAI? [ayusharyan1309@gmail.com](mailto:ayusharyan1309@gmail.com)
