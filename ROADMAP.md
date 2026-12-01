# Roadmap & Experimental Tracks

This file tracks forward-looking work and frozen experiments separately from the shipped Rust `v0.6.3` runtime documented in [`README.md`](README.md).

## Next: Control Lab (Vendor-Neutral Verification Suite)

Kotro's primary open-source direction is **Control Lab** — a reproducible benchmark harness running the same adversarial attacks and benign coding-agent tasks across multiple runtimes (`none`, Docker, Nono, Anthropic `sandbox-runtime`, and Kotro) and publishing comparable JSON/JUnit/Markdown evidence on what each layer prevents, detects, or breaks.

- Full spec: [`docs/roadmap/KOTRO-CONTROL-LAB.md`](docs/roadmap/KOTRO-CONTROL-LAB.md)
- Sequencing: [`docs/roadmap/CONSOLIDATED-NEXT-STEPS.md`](docs/roadmap/CONSOLIDATED-NEXT-STEPS.md)

## Frozen / Experimental: Permit (`run --permit`)

The `run --permit` broker/receipt subsystem remains in-tree with passing tests as a **code-frozen experimental reference** (security/correctness fixes only; no further feature expansion).

- Freeze rationale: [`docs/roadmap/KOTRO-PERMIT-README.md`](docs/roadmap/KOTRO-PERMIT-README.md)
- Alpha claim boundaries: [`docs/launch/PERMIT-ALPHA-CLAIMS.md`](docs/launch/PERMIT-ALPHA-CLAIMS.md)
