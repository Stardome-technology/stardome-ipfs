# Design

## Context

Two independent gaps on both IPFS nodes, verified live 2026-12-14:
sead-core runs with `--fake-verification` (skips `edge_commit` signature
checks, `grpc_server.cpp:948`), and the compose stack has no `restart:`
policy (both stacks stayed down after a clean drain at ~16:27 UTC; only the
host systemd kubo service survived). Pin-token verification is a gateway
concern handled by the `gateway-real-xmss-verification` change in the private
SEAD gateway repository; this change covers the node side.

## Goals / Non-Goals

**Goals**
- Real `edge_commit` verification on both nodes (flag removed).
- Stack self-recovers (restart policies).
- Documented verification posture + precondition.

**Non-Goals**
- Real pin-token verification (gateway change; this repo only bumps the digest
  once 0.2.0 exists).
- Changes to sead-core code (the real path already exists and is tested).

## Decisions

### D1 — Remove the flag outright; no feature toggle

The flag stays available in sead-core for dev/lab use, but production compose
must not carry it. A compose-level toggle would re-invite the shortcut. The
precondition (populated `edge_keys` projection) is already satisfied on both
nodes (audit 2026-12-14: 3/3 MATCH, none revoked) and is enforced operationally
by the existing replication flow, not by new code.

### D2 — `restart: unless-stopped` (not `always`)

Matches operator intent: containers come back after daemon restart/drains, but
an explicit `docker compose stop` (planned maintenance) stays respected.
kubo is untouched (host systemd service).

### D3 — Staged rollout: ipfs2 first

ipfs2 (secondary) gets the flag removal first; observe one full edge pin/commit
cycle (logs show no `FAKE VERIFICATION`, valid commits accepted, no
`ERR_INVALID_SIGNATURE` from known-good edges), then ipfs1. Rollback = revert
compose line + `docker compose up -d`.

### D4 — Gateway bump is a separate task, blocked on the gateway release

The compose gateway digest moves to the `gateway-real-xmss-verification`
release (≥0.2.0) only after that change publishes; until then the node keeps
the 0.1.0 stub for pin tokens (documented as "verification in arrival" in the
dev thread). The two changes stay separable.

## Risks / Trade-offs

- **Valid commits rejected if projection goes stale**: the projection is
  replicated continuously; a rejected commit is loud (403 + log) and
  recoverable. Accepted — silent acceptance of unverified data is worse.
- **Restart loop masking a real fault**: a crash-looping container would now
  restart forever; healthchecks already exist per service and events surface
  via docker events — acceptable for lab-grade infra, revisit with alerting
  if noisy.

## Migration Plan

1. PR compose + docs (flag removal, restart policies).
2. ipfs2: `git pull && docker compose up -d` → verify acceptance of a real
   edge commit + no FAKE VERIFICATION log.
3. ipfs1: same after soak.
4. Later (gateway 0.2.0 published): second small PR bumps the gateway digest
   (task 4 below).

## Open Questions

- None blocking. (Whether pin-replicator needs any retry-on-403 hardening if
  a commit is rejected mid-replication — check during ipfs2 soak.)
