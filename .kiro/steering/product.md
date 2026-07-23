# Athena — Product Summary

Athena is an automated sports trading platform focused on football exchange markets. It continuously monitors betting exchanges (primarily Matchbook), collects football statistics (from APWin), evaluates trading opportunities through configurable strategies, executes Back and Lay trades automatically, and manages risk — all with minimal human intervention.

## Key Concepts

- **Opportunity Detection**: Analyze markets and statistics to find profitable entries
- **Strategy Engine**: Configurable rule-based evaluation of trading opportunities
- **Position Lifecycle**: Pending → Opened → Monitoring → Closing → Closed
- **Risk Management**: Exposure control, daily limits, stop-loss, take-profit
- **Audit Trail**: Every decision and trade is logged and traceable

## Current Phase

Phase 1 — Foundation (MVP): Establishing the technical platform, database schema, authentication, configuration, health monitoring, logging, and Docker environment.

## Target Users

- A single trader (platform operator) who configures strategies, monitors positions, and supervises the engine
- External clients: Next.js Dashboard, future CLI tools, mobile apps

## Constraints

- Football only (initially)
- Matchbook Exchange only (initially)
- APWin for statistics (initially)
- Single-server deployment on Oracle Cloud (Always Free tier)
