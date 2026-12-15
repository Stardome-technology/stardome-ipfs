# Proposal

## Why

The IPFS nodes (`ipfs.stardome.cloud`, `ipfs2.stardome.cloud`) currently verify
**nothing** end-to-end:

1. `sead-core` runs with `--fake-verification` (compose line 49, present since
   stack creation, **no documented rationale**): every accepted `edge_commit`
   logs `FAKE VERIFICATION: skipping signature check`
   (`grpc_server.cpp:948` in the private SEAD core repository). The real verifier path
   exists and the `edge_keys` projection is populated and audited clean
   (2026-12-14: 3/3 edges MATCH on both nodes) — the flag is a development
   shortcut, not a design decision.
2. The gateway's XMSS verifier is a stub (fixed by the
   `gateway-real-xmss-verification` change in the private SEAD gateway repository).

Additionally, the compose stack has **no `restart:` policy**: on 2026-12-14
both stacks exited cleanly (~16:27 UTC, no crash, no reboot) and stayed down —
only the host-level kubo service came back. A reboot or any clean drain takes
the whole SEAD stack with it until someone runs `docker compose up -d` by hand.

## What Changes

- Remove `--fake-verification` from the sead-core command in
  `docker-compose.ipfs-auth.yml`: `edge_commit` signatures are verified against
  the `edge_keys` projection (fail-closed `ERR_INVALID_SIGNATURE`).
- Add `restart: unless-stopped` to sead-core, pin-replicator, and gateway so
  the stack survives daemon restarts and clean drains.
- Bump the gateway image to the `gateway-real-xmss-verification` release
  (≥0.2.0, digest-pinned) once published — the pin-token side of "the node
  verifies". (Sequenced after that change ships; this repo change is not
  blocked on it for the first two items.)
- Document in `SETUP.md`/`README.md` the verification posture: what is
  verified, by which component, and the requirement that the edge projection
  be populated before enabling real verification (it is).

## Capabilities

### New Capabilities
- `ipfs-node-runtime`: runtime assurance requirements for the pinned IPFS node
  stack — real signature verification enabled in production compose, and
  automatic recovery of the compose-managed services.

### Modified Capabilities
<!-- none: openspec/specs/ is empty in this repo -->

## Impact

- `docker-compose.ipfs-auth.yml` (sead-core command, restart policies, gateway
  digest).
- Operational: after the flag removal, any edge_commit with a bad signature is
  rejected (403) instead of silently stored; audited edges are clean, so no
  breakage expected — but a node with an empty/stale `edge_keys` projection
  would reject valid commits, hence the documented precondition and the
  staged rollout (ipfs2 first).
- Companion: `gateway-real-xmss-verification` in the private SEAD gateway
  repository (pin-token verification); this change's gateway bump depends on it.
