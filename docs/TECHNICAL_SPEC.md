# ParentLedger Technical Specification

This document provides a high-level technical overview of the ParentLedger system. For detailed architecture and agent information, see `ARCHITECTURE.md` and `AGENTS.md`.

## System Overview

ParentLedger is an infrastructure-grade software system for co-parenting coordination. It uses a multi-agent AI architecture to enforce custody agreements, optimize schedules, monitor child well-being, and maintain court-ready audit trails.

## Key Principles

1. **Deterministic Rule Enforcement**: Legal rules are enforced with 100% accuracy through deterministic logic
2. **No LLM Decision Making**: LLMs provide explanations only, never make decisions
3. **Transparency**: All decisions are logged and explainable
4. **Neutrality**: System is neutral and fair to both parents
5. **Audit Trail**: Immutable logs suitable for court presentation

## System Flow

```
Parent Request
    ↓
API Gateway (Node.js)
    ├─ Authentication (JWT)
    ├─ Validation
    └─ Rate Limiting
    ↓
Orchestrator Agent (Python/Agno)
    ├─→ Rules Agent → Legal validation
    ├─→ Scheduler Agent → Schedule optimization
    ├─→ Well-Being Guard → Risk assessment
    └─→ Audit Agent → Event logging
    ↓
Final Decision Composition
    ↓
Response to Parent
    ↓
MongoDB Storage (Immutable Audit)
```

## Technology Choices

### Frontend
- **Next.js/Vue.js**: Modern, component-based UI framework
- **Tailwind CSS**: Utility-first CSS for rapid UI development
- **Rationale**: Supports role-based rendering and secure form handling

### Backend
- **Node.js**: Fast, scalable server runtime
- **Express/Fastify**: Lightweight web frameworks
- **JWT**: Stateless authentication
- **Rationale**: Efficient API gateway with good ecosystem support

### Agents
- **Python**: Rich ML/AI ecosystem
- **Agno**: Agentic AI framework for structured agent coordination
- **Rationale**: Supports both deterministic and probabilistic reasoning

### Database
- **MongoDB**: Document-based, flexible schema
- **Event Sourcing**: Immutable audit trail
- **Rationale**: Natural fit for event-driven architecture and audit requirements

### ML/AI
- **scikit-learn**: Mature ML library
- **Logistic Regression, Random Forest, Isolation Forest**: Proven algorithms
- **EWMA**: Simple, effective time-series analysis
- **Rationale**: Interpretable models suitable for legal/ethical contexts

## Security Considerations

- **Authentication**: JWT tokens with role-based access
- **Authorization**: Parent A, Parent B, Mediator roles
- **Encryption**: Data encrypted at rest
- **Audit**: Immutable logs prevent tampering
- **Privacy**: Privacy-by-design principles

## Performance Targets

- **Rules Enforcement**: 100% accuracy
- **Scheduling**: 85-95% optimal solutions
- **Risk Detection**: 70-90% accuracy (improves over time)
- **API Response Time**: < 2 seconds for standard requests
- **Availability**: 99.9% uptime target

## Deployment Strategy

- **Containerization**: Docker for consistent environments
- **Cloud**: AWS/GCP/Azure compatible
- **Message Queue**: Optional RabbitMQ/Redis for async processing
- **Scaling**: Horizontal scaling for agents and API servers
- **Monitoring**: Health checks and performance monitoring

## Development Phases

### Phase 1: Foundation
- Core agent architecture
- Basic rule engine
- Simple scheduler
- Authentication & API gateway

### Phase 2: Intelligence
- ML model integration
- Advanced scheduling
- Risk detection system
- Full audit logging

### Phase 3: Production
- Performance optimization
- Security hardening
- Comprehensive testing
- Documentation completion

## Accuracy Expectations

| Component | Accuracy Target | Notes |
|-----------|----------------|-------|
| Rules Enforcement | 100% | Deterministic logic |
| Scheduling Optimization | 85-95% | Constraint satisfaction problem |
| Risk Detection | 70-90% | Improves with data over time |
| System Consistency | High | Multiple validation layers |

## Data Strategy

1. **Synthetic Data**: Initial development and testing
2. **Anonymized Real Data**: Phase 2 with privacy controls
3. **Federated Learning**: Future enhancement for model improvement

## Compliance & Ethics

- Privacy-by-design
- Transparent decision-making
- Auditability for legal proceedings
- Fair treatment of all parties
- Child safety prioritized

---

For implementation details, refer to:
- `ARCHITECTURE.md` - System architecture
- `AGENTS.md` - Agent system details
- Component README files in each directory

