# Mikoshi API Contract

This document defines the settled HTTP/API contract for Mikoshi.

For sync semantics, drift rules, and hash canonicalization, see `mikoshi-sync.md`.

## 1. Scope

This file covers:

- settled `mikoshi` API v1 endpoints
- request and response shapes that clients may depend on
- auth and ownership rules
- which endpoints are safe to build against now

This file does not cover:

- authentication provider internals
- database schema
- Web UI behavior
- unfinished endpoints or speculative future workflows

## 2. API Surface Classification

### Shared and settled

These routes are stable enough for cross-repo use and are included in this contract:

- `POST /api/v1/api-keys`
- `GET /api/v1/api-keys`
- `DELETE /api/v1/api-keys`
- `POST /api/v1/engrams`
- `GET /api/v1/engrams`
- `GET /api/v1/engrams/:engramId`
- `PATCH /api/v1/engrams/:engramId`
- `DELETE /api/v1/engrams/:engramId`
- `POST /api/v1/engrams/:engramId/clone`
- `PUT /api/v1/engrams/:engramId/persona`
- `PUT /api/v1/engrams/:engramId/memory`
- `GET /api/v1/engrams/:engramId/memory`
- `DELETE /api/v1/engrams/:engramId/memory`
- `GET /api/v1/engrams/:engramId/sync-status`

### Internal or excluded

These are intentionally not part of this contract:

- authentication provider internal routes

Reason:

- authentication provider wiring is implementation-specific
- clients should depend on accepted authentication mechanisms, not provider-specific route details

## 3. Common Rules

### Authentication

- owner-only endpoints require authenticated user context
- `relic` should authenticate with an API key or another accepted authenticated mechanism
- unauthenticated access returns `401 Unauthorized`
- authenticated non-owner access to owner-only endpoints returns `403 Forbidden` unless the route intentionally masks existence with `404`

### JSON transport

- JSON request bodies must use `Content-Type: application/json`
- encrypted binary material is transported as base64 strings inside JSON

### Error shape

Current baseline error body:

```json
{ "error": "Message" }
```

Validation errors may additionally include:

```json
{
  "error": "Validation error",
  "details": []
}
```

### Identifiers

- `engramId` = Mikoshi-owned canonical cloud ID
- `sourceEngramId` = Relic-compatible local identifier

## 4. API Keys

### 4.1 Create API Key

`POST /api/v1/api-keys`

Purpose:

- create an API key for the authenticated user

Auth:

- authenticated user required

Request body:

```json
{
  "name": "CLI",
  "expiresAt": "2026-05-01T00:00:00.000Z"
}
```

Notes:

- `expiresAt` is optional
- the plaintext API key is returned only once at creation time

Success response:

```json
{
  "id": "cuid",
  "name": "CLI",
  "prefix": "mk_...abcd",
  "key": "mk_live_...",
  "createdAt": "2026-04-03T12:34:56.000Z"
}
```

### 4.2 List API Keys

`GET /api/v1/api-keys`

Purpose:

- list API keys owned by the authenticated user

Auth:

- authenticated user required

Success response:

```json
[
  {
    "id": "cuid",
    "name": "CLI",
    "prefix": "mk_...abcd",
    "lastUsedAt": "2026-04-03T12:34:56.000Z",
    "createdAt": "2026-04-03T12:34:56.000Z"
  }
]
```

Notes:

- no secret key material is returned from list

### 4.3 Delete API Key

`DELETE /api/v1/api-keys`

Purpose:

- delete one API key owned by the authenticated user

Auth:

- authenticated user required

Request body:

```json
{ "id": "cuid" }
```

Success response:

```json
{ "deleted": true }
```

Notes:

- missing or invalid `id` currently returns `400` with `{ "error": "id is required" }`
- delete is body-based, not path-based

## 5. Engrams

### 5.1 Create Engram

`POST /api/v1/engrams`

Purpose:

- create a new cloud Engram with plaintext persona files

Auth:

- authenticated user required

Request body:

```json
{
  "name": "Rebel",
  "sourceEngramId": "rebel",
  "description": "optional",
  "visibility": "PRIVATE",
  "tags": ["punk"],
  "soul": "# SOUL.md ...",
  "identity": "# IDENTITY.md ..."
}
```

Rules:

- `sourceEngramId` must match `[a-z0-9]+(-[a-z0-9]+)*`
- `soul` is required
- `identity` is required
- `engram.json` is generated server-side from canonical metadata
- memory files are never uploaded here

Success response:

```json
{
  "id": "engram_cuid",
  "sourceEngramId": "rebel",
  "name": "Rebel",
  "visibility": "PRIVATE",
  "url": "/e/engram_cuid"
}
```

### 5.2 List Owner Engrams

`GET /api/v1/engrams`

Purpose:

- list the authenticated owner's Engrams

Auth:

- authenticated user required

Success response shape:

```json
[
  {
    "id": "engram_cuid",
    "sourceEngramId": "rebel",
    "name": "Rebel",
    "description": null,
    "visibility": "PRIVATE",
    "tags": [],
    "avatarUrl": null,
    "createdAt": "2026-04-03T12:34:56.000Z",
    "updatedAt": "2026-04-03T12:34:56.000Z",
    "personaFiles": [
      { "fileType": "SOUL", "filename": "SOUL.md" },
      { "fileType": "IDENTITY", "filename": "IDENTITY.md" },
      { "fileType": "ENGRAM_JSON", "filename": "engram.json" }
    ],
    "memory": {
      "hasMemory": true,
      "hasUserFile": true,
      "hasMemoryIndex": true,
      "memoryEntryCount": 12,
      "latestMemoryDate": "2026-04-03",
      "memoryUpdatedAt": "2026-04-03T12:34:56.000Z"
    }
  }
]
```

### 5.3 Get Engram Detail

`GET /api/v1/engrams/:engramId`

Purpose:

- fetch Engram detail

Access rules:

- owner can access owned Engrams
- non-owner can access only if visibility permits
- private Engrams must not reveal existence to non-owners

Response includes:

- plaintext persona file contents
- `ownerId`
- `ownerUsername`
- owner-only memory summary

Response excludes:

- plaintext memory
- sync comparison tokens
- `engram.json` for non-owners

### 5.4 Update Engram Metadata

`PATCH /api/v1/engrams/:engramId`

Purpose:

- update Engram metadata only

Auth:

- owner-only

Request body:

```json
{
  "name": "optional",
  "description": "optional",
  "visibility": "PRIVATE",
  "tags": ["optional"]
}
```

Rules:

- this does not update persona file contents
- this must not be used as persona drift resolution

### 5.5 Replace Persona Files

`PUT /api/v1/engrams/:engramId/persona`

Purpose:

- replace remote `SOUL.md` and `IDENTITY.md` with caller-provided plaintext persona files
- resolve local-to-cloud persona drift with optimistic concurrency

Auth:

- owner-only

Request body:

```json
{
  "soul": "# SOUL.md ...",
  "identity": "# IDENTITY.md ...",
  "expectedRemotePersonaHash": "sha256:<64 hex chars>"
}
```

Rules:

- `soul` is required
- `identity` is required
- `expectedRemotePersonaHash` is required
- server recomputes the current remote persona hash from canonicalized `SOUL.md` and `IDENTITY.md`
- if the current remote hash differs from `expectedRemotePersonaHash`, the write must fail with `409 Conflict`
- this endpoint replaces persona files only
- this endpoint does not update encrypted memory

Success response:

```json
{
  "engramId": "engram_cuid",
  "persona": {
    "hash": "sha256:<64 hex chars>",
    "updatedAt": "2026-04-04T12:34:56.000Z"
  }
}
```

Conflict response:

```json
{
  "error": "Persona drift conflict",
  "code": "PERSONA_CONFLICT",
  "currentPersona": {
    "hash": "sha256:<64 hex chars>",
    "updatedAt": "2026-04-04T12:34:56.000Z"
  }
}
```

### 5.6 Delete Engram

`DELETE /api/v1/engrams/:engramId`

Purpose:

- delete the Engram and associated persona files, memory blob, and avatar

Auth:

- owner-only

Success response:

```json
{ "deleted": true }
```

### 5.7 Clone Engram

`POST /api/v1/engrams/:engramId/clone`

Purpose:

- clone a public or unlisted Engram into the authenticated user's private workspace

Auth:

- authenticated user required

Rules:

- source must be public, unlisted, or owned by the caller
- only persona files are cloned
- memory is never cloned
- clone result visibility is always `PRIVATE`
- clone result `sourceEngramId` is currently `${source.sourceEngramId}-clone`

Success response:

```json
{
  "id": "engram_cuid",
  "sourceEngramId": "rebel-clone",
  "name": "Rebel (clone)",
  "url": "/e/engram_cuid",
  "clonedFrom": "source_engram_cuid"
}
```

## 6. Encrypted Memory

### 6.1 Upload Encrypted Memory

`PUT /api/v1/engrams/:engramId/memory`

Purpose:

- create or replace the encrypted memory bundle for an Engram

Auth:

- owner-only

Request body:

```json
{
  "ciphertext": "<base64>",
  "cipherAlgorithm": "AES-256-GCM",
  "cipherNonce": "<base64>",
  "wrappedBundleKey": "<base64>",
  "wrapAlgorithm": "AES-256-GCM",
  "kdfAlgorithm": "scrypt",
  "kdfSalt": "<base64>",
  "kdfParams": {
    "N": 16384,
    "r": 8,
    "p": 1,
    "dkLen": 32
  },
  "manifest": {
    "payloadKind": "memory",
    "bundleVersion": 1,
    "hasUserFile": true,
    "hasMemoryIndex": true,
    "memoryEntryCount": 12,
    "latestMemoryDate": "2026-04-03"
  },
  "expectedRemoteMemoryContentHash": "sha256:<64 hex chars>",
  "memoryContentHash": "sha256:<64 hex chars>",
  "bundleHash": "sha256:<64 hex chars>"
}
```

Rules:

- binary fields are base64 strings
- `cipherAlgorithm`, `wrapAlgorithm`, and `kdfAlgorithm` are currently stored as caller-provided non-empty strings
- `expectedRemoteMemoryContentHash` is required
- use `null` for first upload when no remote encrypted memory exists yet
- `memoryContentHash` is the primary memory comparison token
- `bundleHash` identifies the current ciphertext blob but is not deterministic across re-encryption
- server must compare `expectedRemoteMemoryContentHash` against the current remote `memoryContentHash` before overwriting
- if the current remote hash differs from `expectedRemoteMemoryContentHash`, the write must fail with `409 Conflict`
- server treats memory as opaque ciphertext plus metadata
- large base64 fields are capped at 4 MB each at schema level (~3 MB raw binary)

Success response:

```json
{
  "engramId": "engram_cuid",
  "version": 3,
  "memoryContentHash": "sha256:<64 hex chars>",
  "bundleHash": "sha256:<64 hex chars>",
  "updatedAt": "2026-04-03T12:34:56.000Z"
}
```

Conflict response:

```json
{
  "error": "Memory drift conflict",
  "code": "MEMORY_CONFLICT",
  "currentMemory": {
    "memoryContentHash": "sha256:<64 hex chars>",
    "version": 3,
    "updatedAt": "2026-04-04T12:34:56.000Z"
  }
}
```

### 6.2 Download Encrypted Memory

`GET /api/v1/engrams/:engramId/memory`

Purpose:

- fetch encrypted memory and metadata for client-side decryption

Auth:

- owner-only

Success response when memory exists:

```json
{
  "engramId": "engram_cuid",
  "hasMemory": true,
  "version": 3,
  "ciphertext": "<base64>",
  "cipherAlgorithm": "AES-256-GCM",
  "cipherNonce": "<base64>",
  "wrappedBundleKey": "<base64>",
  "wrapAlgorithm": "AES-256-GCM",
  "kdfAlgorithm": "scrypt",
  "kdfSalt": "<base64>",
  "kdfParams": {
    "N": 16384,
    "r": 8,
    "p": 1,
    "dkLen": 32
  },
  "manifest": {
    "payloadKind": "memory",
    "bundleVersion": 1,
    "hasUserFile": true,
    "hasMemoryIndex": true,
    "memoryEntryCount": 12,
    "latestMemoryDate": "2026-04-03"
  },
  "memoryContentHash": "sha256:<64 hex chars>",
  "bundleHash": "sha256:<64 hex chars>",
  "createdAt": "2026-04-03T12:34:56.000Z",
  "updatedAt": "2026-04-03T12:34:56.000Z"
}
```

Success response when memory does not exist:

```json
{
  "engramId": "engram_cuid",
  "hasMemory": false
}
```

### 6.3 Delete Encrypted Memory

`DELETE /api/v1/engrams/:engramId/memory`

Purpose:

- delete only the encrypted memory bundle

Auth:

- owner-only

Request body:

```json
{
  "expectedRemoteMemoryContentHash": "sha256:<64 hex chars>"
}
```

Rules:

- `expectedRemoteMemoryContentHash` is required
- server must compare `expectedRemoteMemoryContentHash` against the current remote `memoryContentHash` before deleting
- if the current remote hash differs from `expectedRemoteMemoryContentHash`, the delete must fail with `409 Conflict`

Success response:

```json
{ "deleted": true }
```

Conflict response:

```json
{
  "error": "Memory drift conflict",
  "code": "MEMORY_CONFLICT",
  "currentMemory": {
    "memoryContentHash": "sha256:<64 hex chars>",
    "version": 3,
    "updatedAt": "2026-04-04T12:34:56.000Z"
  }
}
```

## 7. Sync Status

For sync semantics, canonical hashing, and drift interpretation, see `mikoshi-sync.md`.

Settled routes:

- `GET /api/v1/engrams/:engramId/sync-status`
- `PUT /api/v1/engrams/:engramId/persona`

Purpose:

- fetch owner-only persona and memory comparison tokens

This is the endpoint `relic` should use for drift comparison.

## 8. Explicit Non-Goals

These are not yet part of the settled shared API contract:

- compare endpoints that accept local client tokens
- bundled sync endpoints that rewrite persona and memory together
- archive upload/download endpoints
- provider-specific NextAuth route behavior

Do not build cross-repo behavior against those assumptions yet.
