# ParentLedger

> A Neutral Agentic AI Co-Parenting Infrastructure

ParentLedger is a neutral, AI-assisted co-parenting coordination system designed to reduce conflict, enforce custody agreements, protect child well-being, and maintain transparent, court-ready records.

**ParentLedger is infrastructure-grade software, not a messaging or social application.**

## 🎯 Core Objectives

- Remove direct conflict between parents
- Enforce custody agreements deterministically
- Provide fair and optimized scheduling
- Monitor child stability through patterns
- Maintain immutable legal audit trails
- Support mediators and courts with evidence

## 👥 Target Users

- Parent A
- Parent B
- Optional: Mediator / Counselor / Court Authority

Parents only interact with structured interfaces. No free-form negotiation.

## 🏗️ System Architecture

```
Parent A/B → API Gateway (Node.js) → Orchestrator Agent → Specialized Agents
                                                           ↓
                    Decision & Schedule Updates ←─────────┴──→ Audit Agent → MongoDB
                    Risk Alerts & Warnings
                    Detailed Audit Logs
```

### Core Agents

1. **Orchestrator Agent** - Central coordinator, produces final system output
2. **Rules Agent** - Deterministic custody enforcement, constraint satisfaction
3. **Scheduler Agent** - Constraint Satisfaction Problem (CSP), multi-objective optimization
4. **Well-Being Guard** - Pattern-based risk detection, stability monitoring
5. **Audit Agent** - Event sourcing, immutable logs, court-ready exports

## 🛠️ Tech Stack

### Frontend
- Next.js (preferred) or Vue.js
- Tailwind CSS
- Role-based UI rendering
- Secure request submission forms
- Schedule & timeline views

### Backend API Layer
- Node.js (Express / Fastify)
- JWT-based authentication
- Request validation & rate limiting
- API gateway for agent communication

### Agentic Intelligence Layer
- Python
- Agno (agentic AI framework)
- Structured tool calling
- Memory management (short-term + long-term)
- Deterministic + probabilistic agent coordination

### Machine Learning
- scikit-learn
- Logistic Regression
- Random Forest
- Isolation Forest
- Rolling statistics (EWMA)

### Database
- MongoDB
- Event-sourced data model
- Immutable audit logs
- Versioned policy storage

### Infrastructure
- Docker
- REST APIs
- Optional message queue (RabbitMQ / Redis)
- Cloud deployment (AWS / GCP / Azure)

## 🔄 System Flow

1. Parent submits a structured request via frontend
2. Node.js API authenticates and validates request
3. Request is forwarded to Orchestrator Agent
4. Orchestrator invokes sub-agents (Rules, Scheduler, Well-Being Guard)
5. Agents return evaluations
6. Final decision is composed
7. Audit Agent records event
8. Parents receive outcome

## 📊 Algorithmic Doctrine

1. **Layer 1:** Deterministic Rule Engine
2. **Layer 2:** Scheduling & Fairness Optimization
3. **Layer 3:** Risk & Stability ML Models
4. **Layer 4:** LLM-Based Explanation Layer
5. **Layer 5:** Immutable Audit Layer

**Important:** LLMs never decide outcomes.

## 📁 Project Structure

```
ParentLedger/
├── frontend/              # Next.js/Vue.js frontend application
├── backend/               # Node.js API server
├── agents/                # Python agentic intelligence layer
│   ├── orchestrator/      # Orchestrator Agent
│   ├── rules/             # Rules Agent
│   ├── scheduler/         # Scheduler Agent
│   ├── well-being/        # Well-Being Guard
│   └── audit/             # Audit Agent
├── ml-models/             # ML risk classifiers
├── database/              # MongoDB schemas and migrations
├── docker/                # Docker configurations
├── docs/                  # Additional documentation
└── tests/                 # Test suites
```

## 🎯 Accuracy Expectations

- **Rules Enforcement:** 100%
- **Scheduling Optimization:** 85-95%
- **Risk Detection:** 70-90% over time
- **System Consistency:** High

## 🔒 Security & Compliance

- Role-based access control
- Encrypted data at rest
- Secure APIs
- Audit immutability
- Privacy-by-design

## ❌ What ParentLedger Is NOT

- ❌ Not a chat app
- ❌ Not a therapist
- ❌ Not a judge
- ❌ Not a social network

## 📝 Data Strategy

- **Phase 1:** Synthetic data generation, edge-case heavy simulation
- **Phase 2:** Anonymized real event data, feature extraction only
- **Phase 3:** Federated learning (future)

## 🚀 Getting Started

_(Coming soon - setup instructions will be added as development progresses)_

## 📄 License

_(To be determined)_

---

**Status:** 🚧 Under Active Development

**Mission:** ParentLedger is coming to take the chaos out of co-parenting, so parents can actually get their lives back.

