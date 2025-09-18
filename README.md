# Final-project-2025-JULYCOHORT.
# 📚 AI Tutor for Personalized Learning

An affordable, offline-capable AI tutoring platform that delivers personalized, step-by-step lessons and adaptive practice for K–12 students in underserved communities.  
Low-bandwidth friendly, mobile-first, and privacy-first.

---

## 🎯 Elevator Pitch
> An AI-powered tutoring platform designed for **students in underserved communities**. It adapts lessons to individual learning speeds, works offline, and runs on low-cost devices to ensure equitable access to quality education.

---

## ✅ Goals & Success Criteria
- Deliver measurable learning gains (+10–20% improvement after 8 weeks).  
- Accessible on low-end Android devices & limited internet (PWA + offline bundles).  
- Keep hosting cost per student **< $1/month at scale**.  

**Metrics tracked**:  
- DAU/MAU  
- Completion rate of recommended activities  
- Learning gain (pre/post assessment)  
- Time-to-first-recommendation (latency)  
- Retention (7/30 day)  

---

## 👩‍🏫 Target Users & Personas
- **Primary:** Students (ages 8–18) in low-income/remote areas (mobile-first).  
- **Secondary:** Local teachers — monitor class progress, assign lessons.  
- **Tertiary:** NGOs/education ministries — track reports, scale deployments.  

---

## 🚀 Minimum Viable Product (MVP)
Core features to launch:  
- User auth & profiles (email/phone-based).  
- Courses & lessons (downloadable offline bundles).  
- AI tutor chat (text-based Q&A, hints from small models).  
- Adaptive recommendations (rule-based + simple model).  
- Activity types: reading, MCQs, short answers.  
- Auto-graded activity attempts with feedback.  
- Teacher dashboard (class roster, student progress).  
- Offline sync (queue actions → sync online).  
- Basic analytics (progress, completion).  

---

## 🔮 Extended Features (Post-MVP)
- Voice-based tutor + TTS for low-literacy learners.  
- Rich interactive activities (drag/drop, coding playground).  
- Retrieval-augmented generation (RAG) for better answers.  
- Tiny on-device model for instant hints.  
- Multilingual support & auto-translation.  
- Certification & skill-based tracks.  
- SMS/USSD integration for notifications.  

---

## 🏗️ Technical Architecture
- **Clients:** React (PWA), React Native (mobile), local SQLite/IndexedDB.  
- **Backend:** FastAPI (Python) or NestJS (TypeScript).  
- **Database:** PostgreSQL (relational core).  
- **Cache:** Redis.  
- **Storage:** S3-compatible storage for media/offline bundles.  
- **Auth:** OAuth2/JWT, phone verification (Twilio/local SMS).  
- **AI Services:**  
  - Lightweight CPU models for student hints.  
  - GPU-backed models for advanced tutoring (optional).  
  - Vector DB (Milvus/Pinecone) for semantic retrieval (later).  
- **Queue/Eventing:** RabbitMQ/Kafka.  
- **Analytics:** ETL → Materialized views → Dashboards.  
- **CI/CD:** GitHub Actions → Docker → Kubernetes/ECS/EKS.  
- **Monitoring:** Prometheus + Grafana, logs in ELK/OpenSearch.  
- **CDN:** For static assets & media delivery.  

---

## 🔄 Data Flow (Typical Request)
1. Student requests next activity → API Gateway.  
2. Session Service fetches `student_profile` from Postgres/Redis.  
3. Adaptive Engine recommends next activity.  
4. Client fetches content (CDN/offline bundle).  
5. Student completes activity → stored locally → synced to API.  
6. Assessment Service grades attempt & updates DB.  
7. Event sent to queue → analytics pipeline updates dashboards.  

---

## 🗄️ Database & Storage Highlights
- Core tables:  
  - `users`, `courses`, `lessons`, `activities`  
  - `activity_attempts`, `sessions`, `student_profiles`, `content_assets`  
- UUIDs as primary keys.  
- `jsonb` for flexible fields with GIN indexes.  
- Media in S3 + CDN for delivery.  

---

## 🛠️ Tech Stack Recommendation
- **Frontend:** React (PWA), React Native (Android-first).  
- **Backend:** FastAPI (Python) or NestJS (TS).  
- **Database:** PostgreSQL (managed: RDS, Cloud SQL, Azure DB).  
- **Cache/Queue:** Redis + RabbitMQ.  
- **AI:** Hugging Face models for prototype; PyTorch/TensorFlow for training.  
- **Vector DB (future):** Milvus or Pinecone.  
- **Hosting:** DigitalOcean/AWS/GCP.  
- **CI/CD:** GitHub Actions.  
- **Monitoring:** Sentry, Prometheus, Grafana.  

---

## 🗓️ MVP Roadmap (7–12 Weeks)
- **Week 0:** Planning & infra setup.  
- **Weeks 1–2:** Backend + DB schema, auth, CRUD APIs.  
- **Weeks 3–4:** PWA/mobile basics, offline sync, teacher dashboard.  
- **Weeks 5–6:** AI tutor (small model), grading pipeline, rec engine.  
- **Weeks 7–8:** Analytics dashboards, beta deployment, pilot testing.  
- **Weeks 9–12:** Voice/TTS option, polish, documentation, NGO onboarding.  

---

## 👥 Team & Roles (Lean Setup)
- 1 Product Manager (part-time).  
- 1–2 Full-stack developers.  
- 1 Mobile developer (or PWA-first).  
- 1 ML engineer (part-time).  
- 1 QA/SRE (shared).  
- 1 Content specialist/curriculum advisor.  

---

## 🔐 Security & Privacy
- Minimal PII — allow anonymous/phone-based accounts.  
- TLS + AES-256 encryption.  
- Consent for data use, export/delete options (GDPR-like).  
- RBAC — students only see own data.  
- On-device processing when possible.  

---

## ⚠️ Risks & Mitigations
- **Connectivity issues** → Offline bundles & sync queues.  
- **Model hallucinations** → Rule-based constraints + human review.  
- **Curriculum mismatch** → Partner with local teachers for content.  
- **AI cost escalation** → Tiered serving (CPU models > GPU only when needed).  

---

## 💵 Deployment & Cost Estimate (MVP)
- Managed Postgres + Redis + S3 + small VM + CDN.  
- ~$100–$800/month (100–1,000 users).  
- AI inference costs vary; start with CPU-friendly models.  

---

## 🌍 Go-to-Market & Partnerships
- Pilot with 1–2 local schools or NGOs.  
- Teacher onboarding + printed guides.  
- Collect pilot feedback & measure learning outcomes.  
- Partner with education ministries/grants for scale.  

---

## 📌 Next Deliverables
- SQL migration scripts for MVP tables.  
- OpenAPI (Swagger) spec for core endpoints.  
- Frontend component plan (PWA).  
- 2–3 month sprint task list with GitHub issue templates.  
- Minimal seed dataset (CSV/JSON) for local DB testing.  

---

## 📜 License
MIT License © 2025  
