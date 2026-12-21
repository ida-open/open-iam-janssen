# Open IAM Janssen Adapter

**Language:** [Deutsch](README.de.md)

## What is Open IAM Janssen Adapter?

The Open IAM Janssen Adapter is intended to become an independently
publishable library for provisioning identities, groups, and approved
attributes in Janssen Server via its SCIM 2.0 component `jans-scim`.
Open IAM defines the desired state, approvals, adoption, and verification;
the adapter is intended to implement the public `ProvisioningTarget`
target contract without its own runtime or database and without changes to
the Open IAM core. Authentication, MFA (including FIDO2), and single sign-on
are not within this adapter's scope.

## What can I do today?

Rules for this section: honest current state — what **now** works, not what
is planned. No success claim without executable evidence.

Current status: The requirements specification is available as a draft;
adapter code, completed technical and architecture views, and ADRs are not
yet available. The following harness commands are available:

- `make help` lists the available Make targets.
- `make baseline-verify` checks the vendored baseline `v7.2.0` offline for
  integrity and completeness.
- `make environment-check` checks the declared host tools against
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` checks documentation references once `d-check` has
  been provided via `make dcheck-fetch`.

## Why Open IAM Janssen Adapter?

Janssen Server supports SCIM natively; the generic SCIM 2.0 connector of the
Open IAM core already covers identities and groups in the RFC core schema.
This adapter is intended to supplement the Janssen-specific parts: approved
extension attributes (custom attributes), target-side ownership marking
(ownership), and verified target semantics. Dual binding of the same target
for the same object type with the core SCIM connector is excluded.

## Core principle

Open IAM remains authoritative for desired state, approvals, and lifecycle;
the adapter implements only the approved target specification. Anything that
cannot be unambiguously assigned or is not approved is rejected before a
write operation rather than taking over accounts owned by others.

## What makes it trustworthy?

- **Process:** [`AGENTS.md`](AGENTS.md) (hard rules), [`harness/README.md`](harness/README.md) (source precedence, gates).
- **Contracts:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*` IDs with acceptance criteria); the technical and architectural views are in [`spec/specification.md`](spec/specification.md) and [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (baseline integrity), `make environment-check` (host tools), `make docs-check-host` (documentation references), and `make gates` (full run); `make help` shows the targets and their prerequisites.
- **Auditability:** Decisions in `docs/plan/adr/`, planning in `docs/plan/planning/`.
