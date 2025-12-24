# ParentLedger Architecture Documentation

## Overview

ParentLedger uses a multi-layered agentic architecture with deterministic rule enforcement and probabilistic risk assessment.

## System Components

### 1. Frontend Layer (Next.js/Vue.js)

- Role-based UI rendering based on user type (Parent A, Parent B, Mediator)
- Structured request forms (no free-form negotiation)
- Schedule visualization and timeline views
- Secure authentication interface

### 2. API Gateway (Node.js)

**Responsibilities:**
- Request authentication (JWT-based)
- Request validation
- Rate limiting
- Routing to agent layer
- Response formatting

**Technology:**
- Express.js or Fastify
- JWT middleware
- Request validation middleware
- Rate limiting middleware

### 3. Agentic Intelligence Layer (Python/Agno)

#### 3.1 Orchestrator Agent

**Role:** Central coordinator

**Responsibilities:**
- Receives requests from API gateway
- Coordinates sub-agents (Rules, Scheduler, Well-Being Guard)
- Composes final decision from agent evaluations
- No rule-breaking authority
- Produces final system output

#### 3.2 Rules Agent

**Role:** Legal & Policy Enforcement

**Responsibilities:**
- Deterministic custody agreement enforcement
- Constraint satisfaction
- Temporal logic checks
- 100% accuracy if rules are correct

**Technology:**
- Constraint satisfaction problem solver
- Rule engine
- Temporal logic validator

#### 3.3 Scheduler Agent

**Role:** Smart Scheduling

**Responsibilities:**
- Constraint Satisfaction Problem (CSP) solving
- Multi-objective optimization
- Fairness balancing
- Generates ranked schedule proposals

**Technology:**
- CSP solver
- Optimization algorithms
- Fairness metrics

#### 3.4 Well-Being Guard

**Role:** Child Safety Monitor

**Responsibilities:**
- Pattern-based risk detection
- Stability monitoring
- Advises on instability patterns
- No blocking authority (advisory only)

**Technology:**
- scikit-learn models
- Logistic Regression
- Random Forest
- Isolation Forest
- Rolling statistics (EWMA)

#### 3.5 Audit Agent

**Role:** Logging & Reports

**Responsibilities:**
- Event sourcing
- Immutable log creation
- Court-ready export generation
- Version control for policy storage

**Technology:**
- Event sourcing framework
- MongoDB for storage
- Export generators

### 4. Data Layer (MongoDB)

**Data Model:**
- **Parent:** Identity, Role, Access permissions
- **Child:** Basic profile, Schedule stability indicators
- **Custody Agreement:** Rules, Limits, Exceptions
- **Schedule:** Time blocks, Ownership, History
- **Audit Log:** Timestamp, Actor, Decision, Explanation, Risk level

**Features:**
- Event-sourced data model
- Immutable audit logs
- Versioned policy storage

## Data Flow

```
1. Parent Request
   ↓
2. API Gateway (Auth + Validation)
   ↓
3. Orchestrator Agent
   ↓
4. Sub-Agents Evaluation:
   ├─ Rules Agent → Legal validation
   ├─ Scheduler Agent → Schedule optimization
   └─ Well-Being Guard → Risk assessment
   ↓
5. Orchestrator composes final decision
   ↓
6. Audit Agent records event
   ↓
7. Response to Parent
   ↓
8. Updates stored in MongoDB
```

## Algorithmic Layers

### Layer 1: Deterministic Rule Engine
- Hard constraints from custody agreements
- Temporal logic validation
- Policy enforcement
- 100% deterministic

### Layer 2: Scheduling & Fairness Optimization
- Constraint satisfaction
- Multi-objective optimization
- Fairness metrics
- Generates ranked solutions

### Layer 3: Risk & Stability ML Models
- Pattern detection
- Anomaly identification
- Stability scoring
- Probabilistic assessment

### Layer 4: LLM-Based Explanation Layer
- Human-readable explanations
- Decision rationale
- Advisory context
- **LLMs never decide outcomes**

### Layer 5: Immutable Audit Layer
- Event sourcing
- Complete audit trail
- Court-ready documentation
- Tamper-proof records

## Security Architecture

- **Authentication:** JWT-based, role-based access control
- **Authorization:** Role-based permissions (Parent A, Parent B, Mediator)
- **Data Protection:** Encryption at rest, secure APIs
- **Audit:** Immutable logs, tamper-proof records
- **Privacy:** Privacy-by-design principles

## Deployment Architecture

- **Containerization:** Docker
- **Message Queue:** Optional (RabbitMQ/Redis) for async processing
- **Cloud:** AWS/GCP/Azure compatible
- **API:** RESTful APIs
- **Scaling:** Horizontal scaling for agents

## Performance Expectations

- **Rules Enforcement:** 100% accuracy
- **Scheduling Optimization:** 85-95% optimal solutions
- **Risk Detection:** 70-90% accuracy over time
- **System Consistency:** High reliability

