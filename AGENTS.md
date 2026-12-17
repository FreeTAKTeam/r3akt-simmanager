# R3AKT SimManager contributor and coding-agent instructions

R3AKT SimManager is the SimManager Rune app (`apps/simmanager`) and the GroundSim game, director and tools (`crates/groundsim`), moved out of DigitalRust by [ADR-031](docs/adr/ADR-031-simmanager-repository.md). The simulation libraries are in DafrionTech/dafrion-sim (DigitalRust ADR-032); the Dionysus UI crates stay in DigitalRust.

## Architecture decisions

This repository has no ADR register of its own yet. Until it does, the governing decisions are DigitalRust's: ADR-031 (this split), ADR-032 (simulation libraries in dafrion-sim), ADR-030 (Experiment Manager) and the RCH map-sharing parts of ADR-027. The copies under `docs/adr/` are reference copies taken at the import; the [DigitalRust register](https://github.com/DafrionTech/DigitalRust/blob/main/docs/adr/README.md) is authoritative until cut-over.

- Name the affected ADR IDs in the plan, issue and PR. If a material architectural choice is not covered, raise it with the owner before implementing it.
- Do not replace, remove or defer an adopted architectural choice silently. New or changed architectural decisions, including library substitutions, need owner approval. Record deviations and corrective issues.
- Keep adopted versus proposed and implemented versus verified separate. A passing test suite is not certification. Report failures, unverified claims and remaining gaps.

## Ownership (must not be duplicated here)

- `digitalrust-simulation`, `digitalrust-simulation-krabmaga`, `digitalrust-simulation-fabric`, `digitalrust-simulation-hybrid` and `digitalrust-simulation-c2sim` (the ADR-028 C2SIM layers; never copy them here) are [dafrion-sim](https://github.com/DafrionTech/dafrion-sim) crates; `dionysus-theme`, `dionysus-visualization` and `dionysus-ui-rune` are DigitalRust crates. Use them as Git dependencies at the immutable revisions in the root `Cargo.toml`; never copy their code, never use a sibling path or a branch. Missing reusable behaviour is added in the owning repository, then the pin is bumped. Battle and game rules stay here, never in dafrion-sim.
- RCH (`r3akt-map-core`, `r3akt-profile-rch`) and LXMF-rs (`lxmf-sdk`) are FreeTAKTeam libraries, pinned by revision in `crates/groundsim/Cargo.toml` behind the `rch-live` feature. Do not reimplement map, marker, LXMF or transport code here.
- Rune lockstep: `rune`, `rune-kit` and the `[patch.crates-io]` entries in the root `Cargo.toml` must use exactly the Rune revision of the pinned DigitalRust revision (its `clients/dionysus-ui-rune/Cargo.toml`). Bump DigitalRust and Rune together.
- A new dependency or interface, and any change to an existing wire contract (director stdin/stdout lines, MCP tools, Fabric events, experiment template schema, run receipts), needs owner review first.
- Keep simulation output marked as simulated and game parameters fictional. Nothing connects to a hub unless the user opts in (`rch-live`, SimManager map sharing).

## Code quality

- Smallest complete change; no duplicated business logic and no second generator.
- `unsafe_code` is forbidden workspace-wide.
- Before committing: `cargo fmt --all --check`, `cargo clippy --workspace --all-targets --all-features -- -D warnings`, `cargo test --workspace --locked --all-features`. Use the toolchain from `rust-toolchain.toml`.
- Keep `Cargo.lock` committed and build with `--locked`; report any dependency version change in the PR.
- In the PR description list the ADR IDs affected (or "none" with the reason), the verification you ran and the remaining risks and open owner decisions.

## Open owner decisions

CI authorization (no workflow is committed yet) and copyright notices (ADR-031).
