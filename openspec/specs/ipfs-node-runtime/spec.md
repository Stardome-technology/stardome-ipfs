# ipfs-node-runtime Specification

## Purpose
Define the runtime assurance posture of the pinned IPFS node stack
(`docker-compose.ipfs-auth.yml`): the node must actually verify the
cryptographic material it accepts (no development shortcuts left in
production compose), and its compose-managed services must recover
automatically after daemon restarts or clean drains.

## Requirements

### Requirement: Production compose runs sead-core with real verification

The sead-core service in `docker-compose.ipfs-auth.yml` SHALL run **without**
`--fake-verification`: every `edge_commit` envelope is signature-verified
against the referenced edge authorization (`edge_keys` projection) and
rejected with `ERR_INVALID_SIGNATURE` when verification fails.

#### Scenario: Valid edge commit accepted

- **WHEN** an edge_commit is posted with a valid XMSS signature matching the
  active edge authorization in the projection
- **THEN** sead-core stores it (subject to the existing authorization checks)

#### Scenario: Invalid edge commit rejected

- **WHEN** an edge_commit is posted with a signature that does not match the
  referenced edge key
- **THEN** sead-core rejects it with `ERR_INVALID_SIGNATURE` (403)
- **AND** nothing is stored

#### Scenario: No fake-verification marker in production compose

- **WHEN** the deployed compose file is inspected
- **THEN** the sead-core command contains no `--fake-verification` flag
- **AND** no `FAKE VERIFICATION` warning appears in the service logs

### Requirement: Compose-managed services recover automatically

Every long-running service in the stack (sead-core, pin-replicator, gateway)
SHALL declare a `restart:` policy (`unless-stopped`) so the stack returns to
running state after a Docker daemon restart, a clean drain, or an unexpected
exit — without manual `docker compose up -d`.

#### Scenario: Stack survives daemon restart

- **WHEN** the Docker daemon restarts (host reboot or daemon upgrade)
- **THEN** sead-core, pin-replicator, and gateway return to `running`
  without operator action

#### Scenario: Clean drain does not leave the stack down

- **WHEN** a service exits cleanly after a SIGTERM drain (as observed
  2026-12-14 on both nodes)
- **THEN** Docker restarts it automatically

### Requirement: Verification posture is documented

`SETUP.md` SHALL state, per component, what the node verifies (edge_commit
signatures via sead-core, pin tokens via gateway `/auth/verify` behind nginx
`auth_request`), and the precondition that the `edge_keys` projection is
populated and current before real verification is enabled.

#### Scenario: Operator reads what is verified

- **WHEN** an operator reads SETUP.md before deploying or upgrading a node
- **THEN** the document lists each verification layer, its enforcing component,
  and the projection-population precondition
