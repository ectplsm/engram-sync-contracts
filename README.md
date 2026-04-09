# Engram Sync Contracts

Shared contract documents and test vectors for Engram sync between local clients and Mikoshi.

This repository is for public, implementation-neutral contract material only.
It is meant to be referenced by multiple codebases, not owned by a single implementation.

## Contents

- `mikoshi-sync.md` — sync semantics, file boundaries, drift rules, and privacy constraints
- `mikoshi-api.md` — settled HTTP/API routes and request/response shapes
- `mikoshi-persona-hash-vectors.json` — persona hash test vectors
- `mikoshi-memory-hash-vectors.json` — memory content hash test vectors
- `mikoshi-sync-compare-vectors.json` — drift comparison test vectors

## Scope

- public, implementation-neutral contract material only
- no local plans
- no handoff notes
- no secrets
- no real user data

## Change Rules

- update the contract before, or in the same change set as, implementation changes that depend on it
- keep examples and vectors synthetic
- avoid provider-specific or repo-internal wording unless the contract truly depends on it

## Non-Goals

- implementation details for a single repo
- local workflow notes
- release plans
- staging-only instructions
