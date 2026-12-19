# R3AKT SimManager

The R3AKT SimManager desktop app and the GroundSim game it runs: a hybrid system-dynamics and agent-based ground exercise with a Human Exercise Director, an experiment template library, managed and reproducible runs, and optional map sharing with a Reticulum Community Hub (RCH).

- `apps/simmanager`: the native Rune app (live map, charts, stock-and-flow and causal diagrams, Experiment Manager, R3AKT map sharing).
- `crates/groundsim`: the GroundSim library and binaries (`groundsim`, `hybrid_director`, `groundsim_mcp`, `rch_marker_sender`, agents and training tools), scenarios and trained agent data.
- `experiments/`: experiment templates and their schema ([guide](experiments/README.md)).
- `docs/`: [simulation documentation](docs/simulation/README.md) and reference copies of the governing ADRs.

The code and its history were moved from [DafrionTech/DigitalRust](https://github.com/DafrionTech/DigitalRust) by [ADR-031](docs/adr/ADR-031-simmanager-repository.md).

## Dependencies by revision

Nothing is copied from the shared libraries; they are Git dependencies at fixed revisions:

- [DafrionTech/dafrion-sim](https://github.com/DafrionTech/dafrion-sim) `a332b64c30644c130545e88fc71c68528ea0ce3e`: the five simulation crates (including `digitalrust-simulation-c2sim`, the ADR-028 C2SIM layers), moved there from DigitalRust by ADR-032 (root `Cargo.toml`).
- DigitalRust `876e8609914fccdb5088b525320bb6b15d84d57f`: `dionysus-theme`, `dionysus-visualization` and `dionysus-ui-rune` (root `Cargo.toml`).
- Rune `c8424ac797a2a7097a3530607c9ecadef37deec6`, the revision that DigitalRust revision uses, with the same `[patch.crates-io]` forks.
- RCH `e806f43fa76827fa9567eb021f6b5810c25635b3` and LXMF-rs `df14417135ad7b20f19a539705594dd8122a0f89`, only with GroundSim's `rch-live` feature (`crates/groundsim/Cargo.toml`).

## Build and run

Requires the Rust toolchain in `rust-toolchain.toml` and, on Linux, `pkg-config`, Fontconfig, xkbcommon and Wayland development packages.

```sh
cargo build --locked -p groundsim --bin hybrid_director
cargo run --locked -p simmanager
```

GroundSim alone: `cargo run --locked -p groundsim -- --console-only` (see [crates/groundsim/README.md](crates/groundsim/README.md)).

Checks:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --locked --all-features
```

## Licence

EPL-2.0 ([LICENSE](LICENSE)). Contributor and agent rules: [AGENTS.md](AGENTS.md).
