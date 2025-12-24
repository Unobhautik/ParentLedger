# ParentLedger Project Structure

## Directory Overview

```
ParentLedger/
├── frontend/                 # Next.js/Vue.js frontend application
│   └── README.md            # Frontend documentation
├── backend/                  # Node.js API server
│   └── README.md            # Backend documentation
├── agents/                   # Python agentic intelligence layer
│   ├── orchestrator/        # Orchestrator Agent (central coordinator)
│   ├── rules/               # Rules Agent (legal enforcement)
│   ├── scheduler/           # Scheduler Agent (optimization)
│   ├── well-being/          # Well-Being Guard (safety monitoring)
│   ├── audit/               # Audit Agent (logging)
│   └── README.md            # Agents documentation
├── ml-models/               # Machine learning models
│   └── README.md            # ML models documentation
├── database/                # MongoDB schemas and migrations
│   └── README.md            # Database documentation
├── docker/                  # Docker configurations
├── docs/                    # Additional documentation
│   ├── ARCHITECTURE.md      # System architecture details
│   └── AGENTS.md            # Agent system documentation
├── tests/                   # Test suites
├── README.md                # Main project README
├── .gitignore               # Git ignore rules
└── PROJECT_STRUCTURE.md     # This file
```

## Component Responsibilities

### Frontend (`frontend/`)
- User interface for parents and mediators
- Role-based UI rendering
- Request submission forms
- Schedule visualization

### Backend (`backend/`)
- REST API server
- Authentication & authorization
- Request validation
- API gateway to agents

### Agents (`agents/`)
- **orchestrator/**: Coordinates all agents
- **rules/**: Enforces custody agreement rules
- **scheduler/**: Optimizes schedules
- **well-being/**: Monitors child safety
- **audit/**: Logs all events

### ML Models (`ml-models/`)
- Risk detection models
- Stability monitoring models
- Pattern recognition models

### Database (`database/`)
- MongoDB schemas
- Data models
- Migration scripts

### Docker (`docker/`)
- Docker Compose files
- Container configurations
- Development environment setup

### Tests (`tests/`)
- Unit tests
- Integration tests
- End-to-end tests

### Docs (`docs/`)
- Architecture documentation
- Agent system documentation
- API documentation
- Development guides

## Development Status

🚧 All components are currently under development.

This structure provides a clear separation of concerns and follows the architectural patterns outlined in the technical specification.

