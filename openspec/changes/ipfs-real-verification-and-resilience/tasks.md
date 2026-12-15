# Tasks

## Phase 1 — Compose changes

- [x] 1.1 `docker-compose.ipfs-auth.yml`: drop `--fake-verification` from the
      sead-core command (line ~49).
- [x] 1.2 Add `restart: unless-stopped` to sead-core, pin-replicator, gateway.
- [x] 1.3 `docker compose config` renders clean; compose lint in review.
      Verified: `docker compose -f docker-compose.ipfs-auth.yml config` exits 0
      with empty stderr; rendered output contains no `--fake-verification` and
      exactly three `restart: unless-stopped` (sead-core, gateway,
      pin-replicator). yamllint (relaxed) flags only findings already present on
      the base revision (long pinned-digest lines, missing final newline);
      nothing introduced by 1.1/1.2.

**Quality gate 1:** `docker compose config` on the changed file matches
expectation (no flag, three restart policies); diff is minimal.

## Phase 2 — Docs

- [x] 2.1 `SETUP.md`: "Verification posture" section — edge_commit verified by
      sead-core against `edge_keys` (projection must be populated/current —
      audit procedure one-liner), pin tokens verified by gateway
      `/auth/verify` (note: real pin verification arrives with gateway
      ≥0.2.0), nginx gates `/api/v0/add` + `pin/add`.
      Done: SETUP.md gained a "Verification posture" section (three-layer
      table: nginx admission gate, gateway `/auth/verify` with the 0.1.0
      stub note, sead-core `edge_commit` fail-closed verification) plus a
      precondition subsection with the audit one-liner
      `curl -s http://localhost:30080/edges/<org_id_hex>/<edge_id_hex>`
      (endpoint confirmed against the gateway `CoreEdges` handler:
      `status:"authorized"` + `edge_pk_hex` MATCH vs the edge_authorization
      event, 404 = no active key). The existing "What verification actually
      checks" note now cross-references the stub status.
- [x] 2.2 `README.md`: one-line pointer to the posture section; remove any
      wording implying tokens are verified with the org key.
      Done: README.md gained a one-line pointer to SETUP.md's
      "Verification posture" section (next to the setup-guide reference), and
      the SEAD Auth Stack intro no longer claims tokens are validated against
      org public keys — it now states the real split (gateway gates pin
      requests at `/auth/verify`; sead-core verifies `edge_commit` events
      against edge authorizations).

**Quality gate 2:** docs match the live compose after Phase 1.

## Phase 3 — Staged rollout (ipfs2 → ipfs1)

- [x] 3.1 Pre-check ipfs2: `edge_keys` projection 3/3 MATCH (re-run audit
      one-liner), stack healthy.
      Verified 2026-12-15 (operator lane, laptop -> ipfs2:2214): stack healthy
      (sead-core/gateway healthy, pin-replicator up, ipfs healthy); projection
      holds exactly 3 rows, 0 revoked, 0 expired; gateway
      `GET /edges/<org>/<edge>` returns `status:"authorized"` with `edge_pk_hex`
      byte-identical to the projection for all three (3/3 MATCH); no
      edge_keys/missing_dependency/ERR_EDGE_NOT_AUTHORIZED lines in 2 h of
      sead-core logs. Evidence mirrored on kanban card t_bebf4c63.
- [x] 3.2 ipfs2: pull branch on host, `docker compose up -d`; confirm no
      `FAKE VERIFICATION` in sead-core logs; one real edge_commit accepted;
      restart policy smoke (`docker stop <sead-core>` → auto-restart? note:
      manual stop is not auto-restarted — test via daemon restart or
      `docker kill` instead).
      Evidence (2026-12-15, operator + orchestrator via ssh): branch @ 4d24cd0
      deployed; compose config: 3x `restart: unless-stopped`, 0x
      `fake-verification`; gateway pulled at 0.2.0 digest pin and healthy;
      no `FAKE VERIFICATION` in logs. Restart smoke via `docker kill` did NOT
      auto-restart: known moby 29.x bug (kill marks HasBeenManuallyStopped for
      any signal; #41302/#47792/#54065) — engine limitation, not a compose
      regression; manual `docker start` recovered it and cleared the flag.
      Follow-up: evaluate `restart: always` for the SEAD services.
- [x] 3.3 Soak one pin/commit cycle on ipfs2 (no `ERR_INVALID_SIGNATURE` from
      known-good edges; pin-replicator retry behavior on rejection checked).
      Evidence (2026-12-15): real attestation from broker1 (receipt
      ea0bd872..., accepted on both edges) -> pin-replicator received pin
      QmZF...TTd (19044 B) at 09:02:42, persisted in pin-replicator.db,
      recursive-pinned in kubo, content readable (19030 B CBOR). Zero
      ERR_INVALID_SIGNATURE / ERR_EDGE_NOT_AUTHORIZED / rejection lines in
      any service log since rollout; 5m verify passes clean. No rejection
      occurred, so retry-on-rejection path not exercised (none triggered).
- [x] 3.4 ipfs1: repeat 3.1–3.2.
      Evidence (2026-12-15, orchestrator via ssh): audit — edge_keys
      projection 3 rows, 0 revoked, 0 expired (id 3 not_after=0 = no
      expiry), 0 ERR_* lines in 2 h of sead-core logs. Rollout — branch
      @ d7660cd, compose config 3x `restart: unless-stopped` / 0x
      `fake-verification`; gateway pulled at 0.2.0 digest pin, all
      containers healthy; no `FAKE VERIFICATION` in logs. Kill smoke
      reproduced the moby 29.x docker-kill/unless-stopped engine bug
      (same as ipfs2), recovered via `docker start`. Note: first pull
      failed `denied` due to stale /root/.docker/config.json ghcr creds
      on ipfs1 (public images must pull anonymously); moved aside to
      config.json.bak-2026-12-15.

**Quality gate 3:** both nodes running real verification, evidence (log
excerpts) in the PR.

## Phase 4 — Gateway bump (blocked on gateway-real-xmss-verification release)

- [x] 4.1 When `gateway:0.2.0` (or later with real XMSS verify) is published:
      bump the compose gateway digest, same staged rollout.
      Done: gateway 0.2.0 published (tag v0.2.0, release pipeline green);
      `docker-compose.ipfs-auth.yml` gateway image bumped to
      `0.2.0@sha256:5043513327a4287ac317408dd127cd4f0d07b213019a0a55f034dde4153d9f17`
      (digest independently verified against the GHCR registry manifest for
      `0.2.0`, OCI multi-arch index). `docker compose config` parses and
      resolves the new pin. Staged rollout / soak evidence tracked under
      gateway change `gateway-real-xmss-verification` 4.3 and gate 4 below.
- [x] 4.2 Update SETUP.md posture section: pin verification no longer
      "in arrival".
      Done: SETUP.md "Verification posture" table row and the org-genesis
      blockquote now state the pinned gateway `0.2.0`
      (`0.2.0@sha256:5043513327a4287ac317408dd127cd4f0d07b213019a0a55f034dde4153d9f17`)
      performs real XMSS pin-token signature verification — no stub wording
      remains (`git grep -n "0\.1\.0" SETUP.md README.md` clean of gateway
      stub references; remaining README `v0.1.0` hits are the unrelated
      uid-10001 image upgrade history).

**Quality gate 4:** forged pin token rejected at nginx gate on ipfs2 (test
evidence), valid edge-service pin accepted.
