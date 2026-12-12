# Foundation fork source register

The source of truth is the committed upstream-derived workspace, not this routing document. [MAINTAINERS.md](../MAINTAINERS.md) records unresolved local authority.

| Area | Existing source | Qualification boundary |
| --- | --- | --- |
| Editor and UI | [Cargo.toml](../Cargo.toml), [crates](../crates), [editor](../crates/editor), [GPUI](../crates/gpui) | Upstream crate tests; fork qualification not established |
| Agent and extension interfaces | [agent](../crates/agent), [extension API](../crates/extension_api), [extensions](../extensions) | Source and behavior-specific tests |
| Build and tooling | [script](../script), [nix](../nix), [flake.lock](../flake.lock), [workflows](../.github/workflows) | Actual owner-gated upstream workflows; no inferred fork release |
| Documentation | [docs/README.md](README.md), [development](src/development) | Upstream documentation tooling and verified local scope |
| License and governance | [LICENSE-GPL](../LICENSE-GPL), [LICENSE-APACHE](../LICENSE-APACHE), [legal](../legal), [GOVERNANCE.md](../GOVERNANCE.md) | Preserve source rights, actual decisions and provider evidence |

This is a bounded initial register, not exhaustive crate ownership. Update affected entries with source changes. No change to existing documentation or generated workflow ownership.
