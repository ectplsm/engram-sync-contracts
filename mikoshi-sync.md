# Mikoshi Sync Contract

This document defines the shared sync contract for Engrams stored locally and synchronized with Mikoshi.

It covers sync scope, file boundaries, drift semantics, encryption boundaries, and conflict rules.

For settled HTTP route shapes and request/response details, see `mikoshi-api.md`.

## 1. Scope

This contract covers:

- Engram sync boundaries between local Relic and cloud Mikoshi
- file ownership and visibility rules
- persona drift and memory drift semantics
- encryption boundary for memory files
- high-level API invariants

This contract does not define:

- concrete database schema
- concrete HTTP route shapes
- CLI output wording
- Web UI layout details

Those belong in implementation-specific documentation.

## 2. Shared Terms

### Engram

An Engram is an OpenClaw `workspace`-compatible persona dataset stored as a set of Markdown files and metadata.

### Persona files

- `SOUL.md`
- `IDENTITY.md`

These define the persona itself.

### Memory files

- `USER.md`
- `MEMORY.md`
- `memory/*.md`

These contain distilled memory and user profile state.

### Archive

- `archive.md`

This is the raw conversation archive written locally by shell hooks.

## 3. Source of Truth

- Persona authoring happens locally.
- Mikoshi is the cloud storage, sharing, and sync backend.
- Mikoshi does not replace local archive logging or local memory distillation workflows.

## 4. File Ownership Rules

### Persona files

- `SOUL.md` and `IDENTITY.md` are stored as plaintext.
- They are not part of automatic memory sync.
- They may be transported by explicit upload / download flows.
- If they differ between local and remote, that is persona drift.
- Persona drift must never be silently merged.

#### Avatar reference interpretation inside `IDENTITY.md`

When `IDENTITY.md` contains an `Avatar` field, clients interpret the field value using these rules:

- a relative path is a local workspace-relative avatar file reference
- an absolute path is a local filesystem avatar file reference
- an `https://` URL is an explicit external fetch source for the client
- an `http://` URL is invalid and must be rejected by the client

For external avatar URLs:

- the client may fetch the image and upload the resulting bytes through the existing avatar upload flow
- the client should prefer a Mikoshi-hosted `avatarUrl` for distribution rather than exposing the original external origin to readers
- the server does not need a new persona API shape for this behavior

This interpretation rule affects client behavior around avatar transport, but it does not change persona hash canonicalization. `IDENTITY.md` remains plain text, and the literal `Avatar` line content is still part of persona drift detection and persona hashing.

### Memory files

- `USER.md`, `MEMORY.md`, and `memory/*.md` are the primary sync target.
- They must be encrypted client-side before upload to Mikoshi.
- Mikoshi stores ciphertext and only the minimum metadata required for storage, timestamps, and sync behavior.
- Memory comparison or merge that requires plaintext must happen on the client side after decryption.

### Archive

- `archive.md` is local-only.
- It must not be uploaded to Mikoshi.
- It must not be downloaded from Mikoshi.
- It must not be part of sync status beyond "unsupported / excluded".

### Compatibility-only files

- `AGENTS.md`
- `HEARTBEAT.md`

These may exist in OpenClaw-compatible workspaces, but they are out of scope for this contract.

## 5. Sync Semantics

### Upload / Download

- Upload and download may transport persona files and encrypted memory files.
- If persona files already exist on the destination and are identical, transfer may proceed without confirmation.
- If persona files differ, explicit overwrite confirmation is required unless the caller has requested non-interactive force behavior.
- Remote persona overwrite must use optimistic concurrency against the last observed remote persona hash.
- A stale overwrite attempt must fail rather than silently replacing a newer remote persona state.

### Sync

- Sync is memory-only.
- Sync does not automatically rewrite `SOUL.md` or `IDENTITY.md`.
- If persona drift exists, sync must surface that clearly as a warning or blocked state.
- Explicit memory overwrite must also use optimistic concurrency against the last observed remote memory content hash.
- A stale memory overwrite attempt must fail rather than silently replacing a newer remote encrypted state.

### Persona overwrite

- Persona overwrite is a separate explicit flow from memory sync.
- The settled API shape for this flow is `PUT /api/v1/engrams/:engramId/persona`.
- The caller must send the full replacement contents for `SOUL.md` and `IDENTITY.md`.
- The caller must also send `expectedRemotePersonaHash`, taken from the last observed remote sync status or equivalent remote persona read.
- If the current remote persona hash differs from `expectedRemotePersonaHash`, Mikoshi must reject the write with `409 Conflict`.
- This flow resolves local-to-cloud persona drift only.
- It does not rewrite encrypted memory and must not be treated as bundled sync.

### Memory overwrite

- Memory overwrite is the existing explicit `PUT /api/v1/engrams/:engramId/memory` flow.
- The caller must send the full encrypted bundle plus `expectedRemoteMemoryContentHash`.
- For the first upload, `expectedRemoteMemoryContentHash` must be `null`.
- For later uploads, `expectedRemoteMemoryContentHash` must come from the last observed remote sync status or equivalent remote memory read.
- If the current remote memory content hash differs from `expectedRemoteMemoryContentHash`, Mikoshi must reject the write with `409 Conflict`.
- This flow resolves local-to-cloud memory drift only.
- It does not rewrite persona files and must not be treated as bundled sync.

### Memory delete

- Remote memory delete is the explicit `DELETE /api/v1/engrams/:engramId/memory` flow.
- The caller must send `expectedRemoteMemoryContentHash`.
- If the current remote memory content hash differs from `expectedRemoteMemoryContentHash`, Mikoshi must reject the delete with `409 Conflict`.
- This keeps delete aligned with the same stale-write protection model as memory overwrite.

### Initial conflict recovery policy

- Conflict recovery happens on the client side after a `409 Conflict`.
- The first recovery slice is intentionally asymmetric between persona and memory.

For `PERSONA_CONFLICT`:

- the client should refetch the current remote persona state
- the client should show plaintext diffs for `SOUL.md` and `IDENTITY.md`
- the user should explicitly choose whether to keep local, keep remote, or cancel

For `MEMORY_CONFLICT`:

- the client should refetch the current remote memory metadata
- the client should show a summary comparison only, not a full plaintext diff
- the initial summary should include at least:
  - `memoryContentHash`
  - `memoryEntryCount`
  - `latestMemoryDate`
  - `hasUserFile`
  - `hasMemoryIndex`
- the user should explicitly choose whether to upload local anyway, pull remote first, or cancel

Not required by this contract:

- automatic memory merge
- decrypted memory diff presentation
- combined persona and memory conflict resolution in one action

### Drift Classes

#### Persona drift

Triggered when either of these differ:

- `SOUL.md`
- `IDENTITY.md`

Persona drift is explicit and safety-sensitive.
It requires user intent to overwrite.

##### Persona hash canonicalization

When a client or server needs a deterministic persona comparison token, it must compute the hash from a shared canonical form.

Scope:

- include `SOUL.md`
- include `IDENTITY.md`
- exclude `engram.json`
- exclude Engram metadata such as name, description, tags, visibility, avatar, owner, and timestamps

Normalization rules:

- treat file content as UTF-8 text
- strip a leading UTF-8 BOM if present
- normalize line endings to `\n`
- strip trailing `\n` characters at end of file
- preserve all other bytes and whitespace exactly as-is

Canonical payload format:

1. literal header `mikoshi.persona.v1`
2. `SOUL.md`
3. UTF-8 byte length of normalized `SOUL.md` content as decimal text
4. normalized `SOUL.md` content
5. `IDENTITY.md`
6. UTF-8 byte length of normalized `IDENTITY.md` content as decimal text
7. normalized `IDENTITY.md` content

These fields are joined with `\n` separators, and the SHA-256 hash is computed over the UTF-8 bytes of that payload.

Output format:

- `sha256:<64 lowercase hex chars>`

If either `SOUL.md` or `IDENTITY.md` is missing, the persona hash is considered unavailable rather than partially computed.

Reference vectors:

- `mikoshi-persona-hash-vectors.json`

#### Memory drift

Triggered when encrypted memory payloads or their decrypted file contents differ:

- `USER.md`
- `MEMORY.md`
- `memory/*.md`

Memory drift is the normal target of sync behavior.

##### Memory content hash canonicalization

When a client or server needs a deterministic memory comparison token, it must compute a content hash from a shared canonical form.

Scope:

- include `USER.md` if present
- include `MEMORY.md` if present
- include `memory/*.md` if present
- exclude `archive.md`
- exclude persona files

Normalization rules:

- treat file content as UTF-8 text
- strip a leading UTF-8 BOM if present
- normalize line endings to `\n`
- preserve all other bytes and whitespace exactly as-is

Canonical payload format:

1. literal header `mikoshi.memory.v1`
2. for each included file, sorted by path ascending:
   - file path
   - UTF-8 byte length of normalized content as decimal text
   - normalized content

These fields are joined with `\n` separators, and the SHA-256 hash is computed over the UTF-8 bytes of that payload.

Output format:

- `sha256:<64 lowercase hex chars>`

If none of the in-scope memory files exist, the memory content hash is considered unavailable rather than computed over an empty payload.

Reference vectors:

- `mikoshi-memory-hash-vectors.json`

#### Client-side drift interpretation

A client determines drift by comparing locally computed hashes against remote tokens from `GET /api/v1/engrams/:engramId/sync-status`:

- no persona drift if local persona hash equals `persona.token.hash`
- no memory drift if local memory content hash equals `memory.token.memoryContentHash`
- mixed drift means both comparisons differ

The server does not classify ahead/behind by itself.

Reference vectors:

- `mikoshi-sync-compare-vectors.json`

## 6. Privacy and Visibility

Visibility levels:

1. `private`
2. `unlisted`
3. `public`

Public or unlisted Engrams may expose:

- `SOUL.md`
- `IDENTITY.md`
- safe metadata such as id, name, owner, visibility, timestamps, avatar URL
- owner identity metadata such as `ownerId` and `ownerUsername`

They must never expose to non-owners:

- `USER.md`
- `MEMORY.md`
- `memory/*.md`
- `archive.md`
- `engram.json`
- private operational metadata

This rule applies to API responses, UI rendering, export behavior, and clone behavior.

## 7. Encryption Boundary

### Plaintext

The following may be transmitted and stored as plaintext:

- minimal Engram metadata
- `SOUL.md`
- `IDENTITY.md`
- non-sensitive public metadata such as `avatarUrl`

### Encrypted

The following must be encrypted client-side before upload:

- `USER.md`
- `MEMORY.md`
- `memory/*.md`

Mikoshi should treat these as opaque blobs plus metadata.

### Excluded

The following must not be transmitted:

- `archive.md`

## 8. Backend / API Invariants

The backend/API design must preserve these invariants:

- persona files are plaintext and diffable
- memory files are encrypted client-side
- `archive.md` is excluded
- persona overwrite is explicit, never silent
- status APIs must be able to report persona drift separately from memory drift
- public APIs must never leak private memory content
- deterministic memory drift comparison must use canonical plaintext-derived `memoryContentHash`, not randomized ciphertext-derived `bundleHash`

## 9. Responsibilities

Client responsibilities:

- local Engram management
- local archive logging
- local memory distillation
- client-side encryption and decryption for memory sync
- local-side merge behavior
- local hash computation for drift comparison

Server responsibilities:

- authenticated cloud storage
- authorization and visibility enforcement
- persona metadata storage
- encrypted memory blob storage and distribution
- stable API surfaces for list, fetch, upload, download, and status

## 10. Non-Goals

This contract does not require:

- syncing `AGENTS.md`
- syncing `HEARTBEAT.md`
- uploading `archive.md`
- server-side interpretation of encrypted memory content
- silent auto-resolution of persona drift

## 11. Change Policy

If behavior in any implementation would violate this contract, update this contract first or in the same change set.

If a rule is temporary or under discussion, do not present it here as settled fact.
