# Open UWP — Universal Welfare Protocol

## Purpose
Official open specification of the Universal Welfare Protocol (draft v0). Social arm of the GovOS family: turns vulnerability into a dynamic engine, senses real household purchasing power ("the market/feira"), and feeds the sibling protocols (UHP/UEP) and the orchestrator (UGP). Social sphere; namespace `u.welfare`; reuses Open USP (`u.service`) for execution/audit and data transport, and Open UDP (`u.delivery`) for physical Last Mile delivery. Applied/visionary context lives in the UHP monorepo `docs/govos/`.

## Context
- **manifest/** — Overview (README) and founding Abstract (PT). Deep spec (contracts/messages/security) is intentionally later, inheriting the UHP structure.
- **REPO_DESCRIPTION.md** — Short description (max 350 chars) for GitHub repo settings.

## Key terms
UWP, u.welfare, GovOS, social determinants (DSS matrix), vulnerability sensor, "the feira" (purchasing power), CadÚnico, Domestic Friction, actionable entities (CRAS, ACS), Immutable Laws (L1–L5 inherited from UHP), Zilda Arns.

## Conventions
- Documentation only. No test files, no code execution. Use pnpm if tooling is ever added.
- Vision/draft status: mechanisms are project hypotheses; integrations with social databases (CadÚnico, eSocial, Open Finance) are points to confirm, sensitive to LGPD.
- Hard invariant: never automatically cut a benefit; on detecting diversion, trigger human/social presence. Thresholds must be deterministic and auditable.

## Retrieval
Use `manifest/README.md` as index. Full vision and inter-protocol relations: UHP monorepo `docs/govos/` (`uwp.md`, `liquecracia.md`).
