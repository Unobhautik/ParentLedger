# ParentLedger Agent System

## Overview

ParentLedger uses a multi-agent system where specialized agents handle different aspects of co-parenting coordination. All agents are coordinated by the Orchestrator Agent.

## Agent Communication Flow

```
API Gateway
    ↓
Orchestrator Agent (coordinates)
    ├─→ Rules Agent
    ├─→ Scheduler Agent
    ├─→ Well-Being Guard
    └─→ Audit Agent (receives from all)
```

## Agent Details

### Orchestrator Agent

**Purpose:** Central coordination and decision composition

**Key Features:**
- Receives requests from API gateway
- Invokes appropriate sub-agents
- Composes final decision from agent outputs
- Ensures no rule-breaking occurs
- Produces final system output

**No Direct Authority:**
- Cannot override Rules Agent decisions
- Cannot make scheduling decisions independently
- Acts as coordinator, not decider

### Rules Agent

**Purpose:** Deterministic legal and policy enforcement

**Responsibilities:**
- Validates requests against custody agreement rules
- Enforces hard constraints (e.g., "no overnight stays on school nights")
- Performs temporal logic checks (e.g., "minimum 2 days notice required")
- Returns PASS/FAIL with detailed reasoning

**Accuracy:** 100% (if rules are correctly defined)

**Technology:**
- Constraint satisfaction solver
- Temporal logic engine
- Rule parser and validator

**Output:**
- Validation status (pass/fail/violation)
- Violation details if applicable
- Rule references

### Scheduler Agent

**Purpose:** Smart scheduling and optimization

**Responsibilities:**
- Solves Constraint Satisfaction Problems (CSP)
- Optimizes for fairness between parents
- Balances multiple objectives:
  - Custody agreement compliance
  - Fair time distribution
  - Child stability (minimize transitions)
  - Parent preferences (when possible)
- Generates ranked schedule proposals

**Output:**
- Ranked list of schedule proposals
- Fairness scores
- Optimization metrics

**Accuracy:** 85-95% optimal solutions

### Well-Being Guard

**Purpose:** Child safety and stability monitoring

**Responsibilities:**
- Pattern-based risk detection
- Stability trend analysis
- Anomaly identification
- Advisory risk scoring

**Key Points:**
- **Advisory only** - does not block requests
- Monitors patterns over time
- Uses ML models for risk assessment
- Provides warnings and recommendations

**ML Models:**
- Logistic Regression (risk classification)
- Random Forest (pattern detection)
- Isolation Forest (anomaly detection)
- EWMA (rolling statistics for trends)

**Output:**
- Risk level (low/medium/high)
- Risk factors identified
- Stability score
- Recommendations (advisory)

**Accuracy:** 70-90% over time (improves with data)

### Audit Agent

**Purpose:** Immutable logging and court-ready documentation

**Responsibilities:**
- Records all events (event sourcing)
- Creates immutable audit logs
- Generates court-ready exports
- Maintains version control for policies
- Tracks all decisions and their rationale

**Data Recorded:**
- Timestamp
- Actor (which parent, system)
- Decision/action taken
- Explanation/rationale
- Risk level (from Well-Being Guard)
- Agent evaluations (Rules, Scheduler, Well-Being)
- Final outcome

**Storage:**
- MongoDB with event-sourced model
- Immutable records (append-only)
- Versioned policy storage
- Exportable formats for legal use

## Agent Coordination Protocol

1. **Request Received:** Orchestrator receives request from API gateway
2. **Parallel Invocation:** Orchestrator invokes Rules, Scheduler, and Well-Being Guard in parallel (where possible)
3. **Evaluation Collection:** Orchestrator collects outputs from all agents
4. **Decision Composition:** Orchestrator composes final decision based on:
   - Rules Agent: Hard constraints (must pass)
   - Scheduler Agent: Best schedule proposal
   - Well-Being Guard: Risk advisory (informational)
5. **Audit Recording:** Audit Agent records complete event
6. **Response:** Final decision returned to API gateway

## Decision Logic

```
IF Rules Agent returns FAIL:
    → Decision: REJECTED
    → Reason: Rules violation
    → Audit: Record violation

ELSE:
    → Decision: APPROVED (with modifications if needed)
    → Schedule: Use top-ranked proposal from Scheduler Agent
    → Warnings: Include any Well-Being Guard risk alerts
    → Audit: Record complete decision with all agent outputs
```

## Agent Independence

Each agent operates independently:
- Rules Agent: Pure deterministic logic
- Scheduler Agent: Optimization algorithms
- Well-Being Guard: ML-based pattern analysis
- Audit Agent: Passive recording

Only Orchestrator has visibility into all agents.

## Error Handling

- If any agent fails, Orchestrator logs error and returns appropriate response
- Rules Agent failures are critical (reject request)
- Scheduler Agent failures: Fallback to simple scheduling
- Well-Being Guard failures: Continue without risk assessment (log warning)
- Audit Agent failures: Critical (system should not proceed if audit fails)

