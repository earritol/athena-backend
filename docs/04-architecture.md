# Athena Technical Architecture

## Overview

Athena follows a Modular Monolith architecture based on Hexagonal Architecture (Ports and Adapters).

The application is organized by business domains while maintaining strict separation between business logic, infrastructure, and external providers.

The architecture allows the platform to evolve into microservices in the future without changing the business model.

---

# Architecture Principles

Athena follows these principles:

- Domain First
- Clean Architecture
- Hexagonal Architecture
- Event-Driven Communication
- Infrastructure as Code
- Configuration by Environment
- Dependency Inversion
- High Observability

---

# High-Level Architecture

                    +----------------------+
                    |   Next.js Dashboard  |
                    +----------+-----------+
                               |
                               |
                         REST / WebSocket
                               |
                    +----------v-----------+
                    |    Athena Backend    |
                    +----------+-----------+
                               |
             +-----------------+------------------+
             |                 |                  |
             |                 |                  |
      PostgreSQL           Redis           External APIs
                                              |
                     +------------------------+------------------------+
                     |                                                 |
                Matchbook                                         APWin
```

---

# Application Layers

The backend is divided into four layers.

## Domain

Contains only business rules.

Examples:

- Strategy
- Position
- Opportunity
- Risk
- Market

This layer has no knowledge of:

- PostgreSQL
- Redis
- NestJS
- Docker

---

## Application

Coordinates business use cases.

Examples:

- Execute Strategy
- Open Position
- Close Position
- Monitor Market

---

## Infrastructure

Responsible for:

- Database
- Redis
- Logging
- Scheduler
- Configuration

---

## Adapters

Responsible for communication with external systems.

Examples:

- Matchbook API
- APWin API
- HTTP Controllers
- WebSocket Gateway

---

# Module Organization

src/

app/

modules/

    health/

    auth/

    users/

    strategy/

    market/

    statistics/

    opportunity/

    trading/

    execution/

    risk/

    audit/

common/

    config/

    database/

    logger/

    events/

    utils/

---

# Data Flow

Football Match

↓

Matchbook API

↓

Market Adapter

↓

Statistics Adapter

↓

Strategy Engine

↓

Risk Engine

↓

Execution Engine

↓

Matchbook API

↓

Audit Event

↓

Dashboard

---

# Event Flow

Every important operation generates an event.

Examples:

MarketUpdated

StatisticsCollected

OpportunityDetected

PositionOpened

PositionClosed

TradeSettled

RiskRejected

ErrorOccurred

---

# Database

Primary Database

PostgreSQL

Responsibilities:

- Trades
- Positions
- Strategies
- Audit
- Configuration

---

# Cache

Redis

Responsibilities:

- Sessions
- Market Cache
- Statistics Cache
- Event Queue

---

# Observability

Every component shall generate:

- Structured Logs
- Audit Events
- Metrics
- Health Checks

---

# Security

Authentication:

JWT

Authorization:

Role-Based Access Control

Secrets:

Environment Variables

Passwords:

Never stored in source code.

---

# Deployment

Current deployment target:

Oracle Cloud

Operating System:

Ubuntu 20.04 LTS

Runtime:

Docker Compose

Future:

Kubernetes compatible.

---

# Design Goals

Athena should:

- Be modular.
- Be testable.
- Be observable.
- Be maintainable.
- Support future scaling.
- Keep business rules independent from infrastructure.
