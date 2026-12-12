# Fork verification

Preserve the upstream [agent rules](AGENTS.md), [documentation guide](docs/README.md), build scripts and test obligations. Inspect the actual changed scope and use relevant native or provider checks. The upstream `run_tests`, `danger`, Nix and nightly-docs jobs are owner-gated; absence or skip of those jobs is not a fork PASS. Record exact head, applicable checks, outcomes, and unavailable evidence.

For local structural alignment, verify all six root entrypoints, the explicit architecture register, original-byte preservation, and the exact in-tree `AGENTS.md` and `CLAUDE.md` symlink targets (`.rules`, regular committed file). The seed's generic regular-file-only guard requires a qualified source-specific adaptation to this layout; no enforcement or guard qualification is claimed. Existing workflows and protections remain unchanged. Do not bypass mandatory tests or infer a qualified release.
