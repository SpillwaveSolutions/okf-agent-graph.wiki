> **Current** — completed plan; plans are frozen once written, a changed design gets a new plan.

# v0.4.0 Quality Foundation

Deliver one release PR that makes AGER scaffolding reproducible, adds deterministic validation and CI, enables native Codex installation, and initializes WikiTicket SDD. Keep the document schema at `ager_version: "0.3.0"` because no breaking schema change is planned.

## Tasks

- [ ] (P0) Initialize WikiTicket SDD and capture the v0.4.0 release plan
- [ ] (P0) Build a complete deterministic AGER scaffold generator
- [ ] (P0) Add standard-library AGER domain validation
- [ ] (P0) Add tests, CI, and strict sample validation
- [ ] (P1) Add native Codex packaging and v0.4.0 documentation

## Acceptance criteria

- A generated scaffold passes AGER validation and OKF strict validation with zero warnings.
- Negative validator fixtures cover missing references, missing controls, unsafe irreversible tools, inline secrets, and incompatible versions.
- Plugin manifests stay version-locked at 0.4.0 while `ager_version` remains 0.3.0.
- All repository and plugin validation checks pass in GitHub Actions.
