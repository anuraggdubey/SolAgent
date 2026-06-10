# SolAgent

SolAgent is a Solana-powered autonomous AI workforce platform for software development workflows. It coordinates specialized AI agents through a central Orchestrator Agent to help developers move from idea to implementation with less manual coordination.

The MVP focuses on a practical agentic engineering workflow: connect a Solana wallet, create a development task, let specialized agents produce reviewable outputs, manage progress in a dashboard, connect results to GitHub, and pay using SOL or USDC.

## Overview

Modern development teams use many disconnected tools: code editors, documentation systems, GitHub, AI assistants, browser research, payment systems, and project trackers. SolAgent brings these workflows into a coordinated agentic layer where AI agents can collaborate around shared task state.

SolAgent is designed to be useful first, ambitious later. The initial version prioritizes clear workflows, reviewable agent outputs, and feasible Solana integrations instead of attempting full autonomous software delivery.

## MVP Scope

The 4-6 week MVP includes:

- Solana wallet authentication
- Agent orchestration dashboard
- Coding Agent
- Documentation Agent
- GitHub Agent
- Basic project and task management
- SOL/USDC payment integration
- Basic task verification records

The MVP does not include a token launch, agent marketplace, enterprise permissions, full browser automation, or fully autonomous production deployment.

## Core Agents

### Orchestrator Agent

Receives user goals, breaks them into subtasks, assigns work to specialized agents, tracks progress, and consolidates results for review.

### Coding Agent

Supports scoped implementation tasks by producing plans, code-oriented outputs, and technical recommendations.

### Documentation Agent

Creates README updates, setup guides, task summaries, and developer-facing documentation.

### GitHub Agent

Prepares repository actions such as issue drafts, pull request summaries, implementation notes, and review-ready GitHub metadata.

## Why Solana

Solana is a strong fit for SolAgent because it provides:

- Fast and low-cost transactions
- Mature wallet infrastructure
- Strong USDC support
- Active developer ecosystem
- Practical foundations for payments, task verification, and future reputation systems

SolAgent uses Solana for wallet authentication, SOL/USDC payments, task verification, and future agent reputation primitives.

## User Flow

1. Connect a Solana wallet.
2. Create a project workspace.
3. Submit a development task.
4. Review the Orchestrator Agent plan.
5. Confirm payment in SOL or USDC.
6. Agents execute assigned work.
7. Review generated outputs in the dashboard.
8. Approve optional GitHub actions.
9. Complete the task and record verification metadata.

## Technical Architecture

SolAgent is planned as a web application with:

- Frontend dashboard for wallet login, task creation, agent progress, and payment status
- Backend API for authentication, task management, orchestration, and integrations
- Agent runtime for orchestrator and specialist agents
- Database for users, projects, tasks, agent runs, payments, and verification records
- Solana integration layer for wallet signatures, payments, and task verification
- GitHub integration for repository workflow support

## Architecture Diagram

```mermaid
flowchart TD
    User[User] --> Frontend[SolAgent Dashboard]
    Frontend --> Wallet[Solana Wallet]
    Frontend --> API[Backend API]
    API --> Auth[Wallet Auth]
    API --> Tasks[Task Service]
    API --> Payments[Payment Service]
    API --> Orchestrator[Orchestrator Agent]
    Orchestrator --> Coding[Coding Agent]
    Orchestrator --> Docs[Documentation Agent]
    Orchestrator --> GitHubAgent[GitHub Agent]
    GitHubAgent --> GitHub[GitHub API]
    Auth --> Solana[Solana Network]
    Payments --> Solana
    Tasks --> DB[(Database)]
    Orchestrator --> DB
```

## Six-Week Roadmap

### Week 1

- Finalize MVP requirements
- Define database schema
- Create project and task models
- Draft dashboard user flows

### Week 2

- Implement Solana wallet authentication
- Build authenticated dashboard
- Add project and task creation
- Add task status views

### Week 3

- Implement Orchestrator Agent MVP
- Add task decomposition
- Implement Coding Agent MVP
- Store agent run outputs

### Week 4

- Implement Documentation Agent MVP
- Add GitHub repository connection
- Prepare issue or pull request metadata
- Add user approval flow

### Week 5

- Add SOL/USDC payment flow
- Verify payment transaction status
- Add task verification records
- Connect payment state to task execution

### Week 6

- Complete end-to-end testing
- Polish dashboard UX
- Prepare deployed demo
- Record reviewer walkthrough
- Finalize documentation

## Grant Deliverables

The expected MVP deliverables are:

- Deployed SolAgent MVP demo
- Wallet-based authentication
- Agent orchestration dashboard
- Coding Agent MVP
- Documentation Agent MVP
- GitHub Agent MVP
- Basic task management
- SOL/USDC payment integration
- Basic task verification mechanism
- Professional documentation and reviewer walkthrough

## Repository Status

This repository currently contains grant submission and project planning materials for SolAgent. Production implementation is intentionally out of scope for the grant proposal materials.

## License

License to be determined before public release.
