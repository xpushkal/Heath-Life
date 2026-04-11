# 🏥 MediRoute AI — Healthcare Navigator & Cost Estimator

> **"Kayak for Healthcare"** — India's Decision-Intelligence Layer for Medical & Financial Choices

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/yourrepo/mediroute-ai)
[![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20Android%20%7C%20Web-lightgrey.svg)](https://github.com/yourrepo/mediroute-ai)
[![Language Support](https://img.shields.io/badge/languages-English%20%7C%20Hindi-orange.svg)](https://github.com/yourrepo/mediroute-ai)
[![DPDP Compliant](https://img.shields.io/badge/DPDP%202023-Compliant-success.svg)](https://github.com/yourrepo/mediroute-ai)

---

## 📌 Overview

MediRoute AI is a **decision-intelligence platform** that bridges India's healthcare information gap. It translates a patient's natural language description of symptoms or conditions into a structured clinical pathway, surfaces ranked hospital and doctor options based on transparent scoring, and delivers a component-level cost estimate with confidence indicators — all in a single conversational interface.

> ⚠️ **Important:** MediRoute AI is a decision-support tool. It does **NOT** provide medical diagnoses or treatment prescriptions. All outputs are informational estimates intended to support — not replace — consultation with a qualified medical professional.

---

## 🎯 The Problem

India's healthcare system suffers from deep **information asymmetry**:

| Problem | Impact |
|---|---|
| Inability to identify the right provider for a specific condition | Suboptimal hospital selection, delayed treatment, worse health outcomes |
| Lack of cost transparency and pricing predictability | Financial anxiety, deferred care, surprise billing, loan defaults |
| Wide inter-hospital cost variation with no standardization | Inability to pre-approve healthcare loans; high insurer uncertainty |
| No structured mapping from symptom → procedure → cost | Decision paralysis for patients in Tier 2/3 markets |

---

## 💡 Core Value Proposition

```
Patient Intent → Clinical Pathway → Provider Selection → Cost Estimation
```

MediRoute AI is not a search engine. It is a **structured reasoning system** that transforms ambiguous patient input into actionable medical-financial intelligence — empowering better decisions for patients, lenders, and insurers alike.

---

## ✨ Features

### 🧠 FR-01: Natural Language Intake & Clinical Mapping
- Accepts free-text symptom descriptions, condition names, procedure names, and preference queries
- Extracts entities: body part, severity, duration, age, gender, comorbidities, location, budget
- Maps to **ICD-10** codes and **SNOMED CT** clinical concepts
- Generates up to 3 clarification questions when confidence < 0.6
- Supports **English and Hindi** at launch (Tamil, Telugu, Kannada, Marathi in v2)
- Confidence score on every output — never returns a diagnosis

### 🏨 FR-02: Provider Discovery & Ranking Engine
Transparent, multi-signal scoring across 8 dimensions:

| Signal | Weight |
|---|---|
| Specialization relevance | 20% |
| Hospital tier / procedure volume proxy | 15% |
| Cost tier classification | 15% |
| Aggregate public rating (Google, Practo) | 15% |
| Condition-specific NLP review sentiment | 10% |
| NABH / JCI accreditation status | 10% |
| Distance from user location | 10% |
| Estimated appointment wait time | 5% |

> No paid placement. Rankings are purely signal-based.

### 💰 FR-03: Treatment Cost Estimation Engine
Component-level cost breakdowns with geographic and comorbidity adjustments:

- Procedure / Surgery Cost
- Surgeon & Specialist Fees
- Hospital Stay (General / Semi-Private / Private / ICU)
- Pre & Post Procedure Diagnostics
- Anaesthesia
- Post-Procedure Medication (30-day supply)
- Complication Contingency

**Adjustment Factors:**
- Geographic pricing: Metro vs Tier 2 vs Tier 3 multipliers
- Hospital tier: Budget (0.6×) / Mid-tier (1.0×) / Premium (1.6×)
- Age: Elderly (>60) adds 15–25% to complication and stay costs
- Comorbidities: Diabetes +10%, Cardiac History +20%, Obesity +8%

### 🔗 FR-04: Multi-Source Intelligence Layer
- Hospital directories (NHP, Practo, Google)
- NABH accreditation registry
- NLP-processed public reviews with fake review detection
- Procedure cost benchmarks (synthetic + public)
- ICD-10 / SNOMED CT ontologies

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PRESENTATION LAYER                           │
│   React Native App  │  Web PWA  │  WhatsApp Bot  │  Lender Portal  │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│                       CONVERSATION ENGINE                           │
│   Dialogue Manager  │  Intent Classifier  │  Clarification Engine  │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
        ┌───────────────────────┼────────────────────┐
        ▼                       ▼                    ▼
┌───────────────┐   ┌───────────────────┐  ┌────────────────────┐
│   CLINICAL    │   │    PROVIDER       │  │  COST ESTIMATION   │
│ INTELLIGENCE  │   │  INTELLIGENCE     │  │     ENGINE         │
│               │   │                   │  │                    │
│ ICD-10 Mapper │   │ Hospital Aggreg.  │  │ Benchmark Store    │
│ SNOMED CT     │   │ Ranking Engine    │  │ Adjustment Engine  │
│ Pathway Res.  │   │ NLP Reviews       │  │ Confidence Scorer  │
│ Comorbidity   │   │ Geolocation Svc   │  │ Component Calc.    │
└───────┬───────┘   └─────────┬─────────┘  └─────────┬──────────┘
        └───────────────────── ┼ ──────────────────────┘
                                ▼
┌───────────────────────────────────────────────────────────────────┐
│                          DATA LAYER                               │
│   Hospital DB  │  Procedure Benchmarks  │  Review Index  │  Session│
└───────────────────────────────┬───────────────────────────────────┘
                                ▼
┌───────────────────────────────────────────────────────────────────┐
│              API GATEWAY (REST + GraphQL, OAuth 2.0)              │
│              Lender API  │  Insurer Webhooks  │  Rate Limiting    │
└───────────────────────────────────────────────────────────────────┘
```

**Key Technical Decisions:**
- **LLM backbone:** Fine-tuned model on medical ontology + Indian healthcare corpus
- **RAG architecture:** Hospital profiles & procedure benchmarks retrieved at inference time
- **Ranking engine:** Weighted multi-signal scoring — no black-box ML
- **Cost engine:** Structured rules + regression model ensemble with calibrated confidence intervals
- **Data freshness:** Hospital data refreshed weekly; review data refreshed daily

---

## 📊 Confidence Score System

| Score Range | User Message |
|---|---|
| 0.8 – 1.0 (High) | Estimate based on strong data signals. Relatively reliable for planning. |
| 0.6 – 0.79 (Moderate) | Estimate based on available data. Actual costs may vary by 20–30%. |
| 0.4 – 0.59 (Low) | Limited data available. Use as a rough guide only. Verify directly with hospital. |
| < 0.4 (Very Low) | Insufficient data for reliable estimate. We strongly recommend calling the hospital. |

---

## 🧩 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React Native (iOS/Android), Web PWA |
| Messaging | WhatsApp Business API |
| NLP / AI | Fine-tuned LLM + RAG pipeline |
| Clinical Ontologies | ICD-10, SNOMED CT |
| Backend | Stateless microservices |
| API | REST + GraphQL, OAuth 2.0 |
| Security | AES-256 (at rest), TLS 1.3 (in transit) |
| Compliance | DPDP Act 2023, WCAG 2.1 AA |
| Monitoring | Distributed tracing, model performance monitoring, bias audit |

---

## 🚀 Getting Started

### Prerequisites

```bash
Node.js >= 18.x
Python >= 3.10
Docker & Docker Compose
```

### Installation

```bash
# Clone the repository
git clone https://github.com/yourrepo/mediroute-ai.git
cd mediroute-ai

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys and configuration

# Start services with Docker Compose
docker-compose up -d

# Run database migrations
npm run migrate

# Seed procedure benchmark data
npm run seed:benchmarks

# Start development server
npm run dev
```

### Environment Variables

```env
# API Configuration
API_BASE_URL=http://localhost:3000
API_VERSION=v1

# LLM Configuration
LLM_MODEL_ENDPOINT=your_llm_endpoint
LLM_API_KEY=your_api_key

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/mediroute

# WhatsApp Business API
WHATSAPP_API_TOKEN=your_token
WHATSAPP_PHONE_NUMBER_ID=your_id

# External Services
GOOGLE_MAPS_API_KEY=your_key
PRACTO_API_KEY=your_key
```

---

## 📡 API Reference

### Provider & Cost Estimation Endpoint

**POST** `/api/v1/query`

**Request:**
```json
{
  "query": "chest pain when I climb stairs, I'm 34, diabetic",
  "location": { "city": "Nagpur", "tier": "2" },
  "budget_preference": "mid",
  "language": "en"
}
```

**Response:**
```json
{
  "query_id": "mrai_20250401_xyz789",
  "condition": {
    "name": "Coronary Artery Disease",
    "icd10": "I25.1",
    "confidence": 0.82
  },
  "recommended_procedure": "Percutaneous Coronary Intervention (Angioplasty)",
  "providers": [
    {
      "name": "ABC Heart Institute",
      "city": "Nagpur",
      "distance_km": 5.2,
      "ranking_score": 78,
      "tier": "mid",
      "accreditation": ["NABH"],
      "cost_estimate": {
        "total_range": [200000, 368000],
        "components": {
          "procedure": [120000, 200000],
          "hospital_stay": [30000, 60000],
          "medication": [15000, 30000],
          "contingency": [15000, 40000]
        },
        "confidence_score": 0.68,
        "adjustments_applied": ["diabetes_complication_risk", "tier2_city_factor"]
      }
    }
  ],
  "risk_flags": ["diabetes_may_extend_recovery"],
  "disclaimer": "This is an estimate for informational purposes only. Not a medical diagnosis."
}
```

---

## 🗺️ Roadmap

| Phase | Timeline | Key Deliverables |
|---|---|---|
| **Phase 1 — Foundation** | Months 1–3 | Clinical mapping engine, hospital data pipeline, cost benchmark store, MVP API |
| **Phase 2 — Product Launch** | Months 4–6 | Mobile app, Web PWA, WhatsApp bot, Lender API, 50-city launch |
| **Phase 3 — Intelligence Layer** | Months 7–9 | NLP review pipeline, personalization, comorbidity refinement, Insurer API |
| **Phase 4 — Scale & Reach** | Months 10–12 | Regional languages (Tamil, Telugu, Kannada), voice input, 200-city coverage |
| **Phase 5 — Ecosystem** | Year 2 | Hospital direct partnerships, real-time pricing API, appointment booking, EMR integration |

---

## ⚡ Performance Targets

| Metric | Target |
|---|---|
| Query-to-result latency (P95) | < 5 seconds |
| Lender API response time | < 2 seconds |
| Concurrent users (launch) | 10,000 |
| Platform uptime | 99.5% monthly SLA |
| Clinical mapping accuracy (ICD-10) | > 85% precision |
| Cost estimate within ±20% of actual | > 70% of cases |
| Provider ranking NPS | > 50 |

---

## 🔒 Privacy & Compliance

- **DPDP Act 2023** compliant — India's Digital Personal Data Protection Act
- **WCAG 2.1 AA** accessibility compliance
- Queries anonymized by default — no PII stored without explicit consent
- AES-256 encryption at rest; TLS 1.3 in transit
- Regular penetration testing
- Bias audit pipeline for ranking and cost estimation models

---

## 🛡️ Responsible AI

MediRoute AI is built with responsible AI at its core:

- ✅ Every output includes a **calibrated confidence score**
- ✅ Queries below confidence 0.5 trigger **explicit uncertainty disclosure**
- ✅ **No diagnostic language** in any output — ever
- ✅ Persistent **"Verify with hospital" CTA** before financial commitment
- ✅ **No paid placement** in provider rankings
- ✅ Transparent **ranking score breakdown** available to every user
- ✅ **Simplified language mode** for low-literacy users
- ✅ Fake review detection to prevent gaming of provider rankings

---

## 🗂️ Out of Scope (v1.0)

- Medical diagnosis or treatment prescription
- Real-time hospital bed / OT availability
- Actual appointment booking engine
- Proprietary hospital pricing datasets
- EHR / EMR integration
- Insurance claim processing or adjudication
- Direct patient-doctor video consultation
- Drug interaction checking

---

## 👥 Target Users

| Persona | Profile |
|---|---|
| **Urban Patient (Tier 1)** | Working professional needing specialist, cost estimate, and financing options |
| **Caregiver (Tier 2)** | Managing a family member's chronic condition across multiple hospitals |
| **Rural Caregiver (Tier 3)** | Low digital literacy; needs WhatsApp-compatible, simplified interface |
| **Healthcare Lender (NBFC)** | Needs structured cost estimates with confidence scores for loan pre-approval |
| **Health Insurer Analyst** | Requires cost benchmarks for pre-authorization and claims validation |

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add some amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and development process.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

**MediRoute AI Team**
- Project Link: [https://github.com/yourrepo/mediroute-ai](https://github.com/yourrepo/mediroute-ai)
- Hackathon: Problem Statement 4(b) — AI Healthcare Navigator & Cost Estimator
- Target Market: India — Tier 1, Tier 2, Tier 3 Cities

---

> *"Empowering every Indian patient with the information needed to make confident healthcare decisions — regardless of their location, literacy, or financial background."*