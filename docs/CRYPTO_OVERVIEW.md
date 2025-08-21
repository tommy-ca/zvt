# ZVT Crypto Integration Overview

Status: 2025-08-18 • Branch: `cursor/review-feature-branch-and-improve-roadmap-9152`

This overview orients contributors to the crypto market integration effort, summarizing current status, where things live, and what to do next.

## What’s implemented

- Domain models and schemas (preview):
  - Entities: `CryptoAsset`, `CryptoPair`, `CryptoPerp`
  - Kline schemas: `CryptoPair{level}Kdata`, `CryptoPerp{level}Kdata` (bfq)
  - Tick schemas: `CryptoTrade`, `CryptoOrderbook`, `CryptoFunding`
  - Code: `src/zvt/domain/crypto/`

- Data services (implemented and tested):
  - Historical loader: `src/zvt/services/crypto/data_loader.py`
  - Real-time streaming: `src/zvt/services/crypto/stream_service.py`
  - REST ingestion: `src/zvt/services/crypto/api_ingestion.py`
  - Exchange connectors: `src/zvt/services/crypto/connectors/` (Binance, OKX, Bybit, Coinbase)

- Test suites (comprehensive): see `tests/crypto/`
  - Summary: `tests/crypto/CRYPTO_TESTING_SUMMARY.md`

## Start here (docs map)

- RFC: `docs/rfcs/2025-02-crypto-domain-architecture.md`
- Market spec: `docs/specs/CRYPTO_MARKET_SPEC.md`
- API spec: `docs/specs/CRYPTO_API_SPECIFICATION.md`
- Database migration: `docs/specs/CRYPTO_DATABASE_MIGRATION.md`
- Test strategy: `docs/specs/CRYPTO_TEST_STRATEGY.md`
- Implementation readiness: `docs/specs/IMPLEMENTATION_READINESS_CHECKLIST.md`
- Epic 2 plan: `docs/specs/EPIC_2_DETAILED_IMPLEMENTATION_PLAN.md`
- Specs-driven workflow: `docs/process/SPECS_DRIVEN_WORKFLOW.md`
- Connector guide: `docs/guides/ADD_CRYPTO_DATA_CONNECTOR.md`
- Roadmap (enhanced/canonical for crypto): `ZVT_STEERING_ROADMAP_UPDATED.md`
- Roadmap improvements: `docs/ROADMAP_IMPROVEMENTS.md`

## Quick start (dev)

Run the crypto service tests:

```bash
python -m pytest tests/crypto -q
```

Service modules (entry points and examples are described in the specs and tests):
- Loader: `src/zvt/services/crypto/data_loader.py`
- Stream: `src/zvt/services/crypto/stream_service.py`
- API ingestion: `src/zvt/services/crypto/api_ingestion.py`

## Roadmap status (high level)

- Epic 1 (Architecture & RFC): COMPLETE
- Epic 2 (Core crypto domain impl): READY TO START
- Exchange connectors: Implemented for Binance/OKX/Bybit/Coinbase (initial versions)
- Service integration: Validated via tests and integration specs

Refer to `ZVT_STEERING_ROADMAP_UPDATED.md` for detailed, living status and success metrics.

## Consolidation notes

- Prefer `ZVT_STEERING_ROADMAP_UPDATED.md` as the canonical roadmap for crypto work. The legacy `ZVT_STEERING_ROADMAP.md` remains as the cross-project governance and high-level roadmap.
- This file (`docs/CRYPTO_OVERVIEW.md`) is the single on-ramp for new contributors; keep links and status current.

## Next steps (prioritized)

1) Implement Epic 2 per `docs/specs/EPIC_2_DETAILED_IMPLEMENTATION_PLAN.md` with 95%+ coverage.
2) Stand up Binance end-to-end (testnet): loader + stream + ingestion across 10 symbols for a 48h soak.
3) Integrate recorder framework bindings and persistence for crypto schemas; measure query performance.
4) Expand to OKX/Bybit/Coinbase using the connector pattern; turn on cross-exchange validation.
5) Production hardening: metrics, alerting, key management, and runbooks.

## Contact and contributing

- Contribution guide: `CONTRIBUTING.md`
- PR checklist and instructions: `PULL_REQUEST_INSTRUCTIONS.md`

