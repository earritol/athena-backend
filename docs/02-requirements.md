# Athena Requirements

## Introduction

This document defines the functional and non-functional requirements for Athena.

Athena is an automated football sports trading platform that continuously analyzes exchange markets, evaluates trading opportunities using configurable strategies, executes trades automatically, manages risk, and provides complete visibility of every operation.

---

# Scope

The first version of Athena includes:

- Football market monitoring
- Statistics collection
- Opportunity detection
- Strategy evaluation
- Automated trade execution
- Position monitoring
- Risk management
- Trading dashboard
- Audit logging

The first release focuses exclusively on Matchbook Exchange.

---

# Actors

## Trader

A human operator responsible for supervising Athena.

Responsibilities:

- Configure strategies
- Start or stop the engine
- Review open positions
- Review closed trades
- Override automatic decisions
- Configure risk parameters

---

## Trading Engine

Responsible for:

- Monitoring football markets
- Evaluating opportunities
- Executing strategies
- Managing positions
- Closing trades

---

## External Providers

### Matchbook

Provides:

- Markets
- Odds
- Bet execution
- Bet settlement

---

### APWin

Provides:

- Football statistics
- Historical performance
- Team metrics

---

# Functional Requirements

## FR-001

Athena shall continuously monitor football exchange markets.

---

## FR-002

Athena shall collect football statistics before evaluating any opportunity.

---

## FR-003

Athena shall execute the configured betting calculator before opening a position.

---

## FR-004

Athena shall open Back or Lay positions automatically when all strategy conditions are satisfied.

---

## FR-005

Athena shall continuously monitor every open position.

---

## FR-006

Athena shall automatically close positions according to the active strategy.

---

## FR-007

Athena shall enforce configurable risk limits.

---

## FR-008

Athena shall record every relevant event generated during the trading lifecycle.

---

## FR-009

Athena shall expose the current engine status.

---

## FR-010

Athena shall allow manual intervention at any moment.

---

# Non-Functional Requirements

## Performance

The platform shall support multiple simultaneous football matches.

---

## Reliability

The platform shall recover automatically after unexpected failures.

---

## Security

Secrets shall never be stored inside the source code.

---

## Availability

The trading engine shall operate continuously.

---

## Observability

Every operation shall generate logs.

Every trade shall be auditable.

Every decision shall be traceable.

---

## Maintainability

Every module shall have a single responsibility.

Modules shall be loosely coupled.

The architecture shall support future extensions.

---

# Constraints

Current version:

- Football only.
- Matchbook only.
- APWin only.
- PostgreSQL.
- Redis.
- Docker.
- Oracle Cloud.
- Single server deployment.

---

# Acceptance Criteria

The MVP is considered complete when Athena can:

- Detect a football opportunity.
- Execute the betting calculator.
- Open a Back trade.
- Monitor the position.
- Close the trade automatically.
- Record every generated event.
- Display the trade inside the dashboard.
