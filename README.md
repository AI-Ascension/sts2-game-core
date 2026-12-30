<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="sts2-game-core by AI Ascension" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**AI Ascension** · [All repositories](https://github.com/AI-Ascension) · [Docs](docs/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)
<!-- showcase:nav:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-dark.svg">
  <img alt="AI-Ascension — Inspect how AI requests to a game get fenced, one Rust contract at a time. Runtime: unverified. Deterministic tests: confirmed." src="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

# STS2 Domain Core

---

## About

This repository is the host-independent core of the STS2 build. It holds domain state, action proposals, identity and generation values, validation, typed errors and deterministic policy rules. It does no I/O. The game mod is its main future consumer.

Part of [Ascension](https://github.com/AI-Ascension/sts2-harness), the AI Ascension flagship toolkit. The repository slug remains `sts2-game-core` until an approved rename; **The Climb — by AI Ascension** uses its bounded domain contracts when a run needs them.

Status: active Git-backed target repository. It contains one small, pure Rust core package plus its target-local policy tool.

**Status:** deterministic in-memory tests `confirmed` at the pinned commit · runtime, host, and game compatibility `unverified` · nothing is live.

**Proof:** [45-second browser replay](https://ai-ascension.github.io/proof.html) · [Evidence ledger](https://ai-ascension.github.io/evidence.html) · [This repository on the map](https://ai-ascension.github.io/repositories.html#sts2-game-core)

### Owner and consumers

The core maintainers own host-independent STS2 domain state, action descriptions, identity and generation values, validation, typed domain errors, and deterministic policy. The `sts2-game-mod` target is the primary future consumer at the host boundary. The initialized `sts2-game-core` package is under `crates/core`; its public seam is covered by deterministic tests. No sibling target may reach into core internals.

### Non-goals and boundaries

Core does not own HTTP, MCP framing or tools, gateway lifecycle/routing, process management, filesystem or persistence behavior, clocks, model/provider behavior, concrete host objects, loader/FFI behavior, or authoritative host mutation. The mod owns host authority and main-thread translation; gateway owns the lifecycle/routing control plane; MCP is a thin adapter; harness owns coordination, experiments, and artifacts.

AI-Ascension is an independent project. It is not affiliated with or endorsed by Mega Crit or Valve and grants no rights to game files, assets, or marks.

## Install

The crates are not published (`publish = false`). Use them from a checkout of this repository. `rust-toolchain.toml` pins Rust 1.97.1, and rustup uses that pin. To install the pinned toolchain with the same components as CI:

```bash
rustup toolchain install 1.97.1 --profile minimal --component clippy --component rustfmt --no-self-update
```

## Quick Start

From the repository root, run the policy checker and the core tests:

```bash
cargo run --locked --package repo-policy -- --strict
cargo test --workspace --all-targets --all-features --locked
```

## Usage

The library crate is `sts2_game_core`. The examples below use its public API.

### Semantic seam

The package provides typed `Identity`, `SessionId`, `Generation`, `Phase`, `State`, `Action`, and `Request` values, pure `validate` logic, and checked application of accepted proposals. The POC models one actor-owned bounded resource: `use_budget` changes available units, generation, and settled-effect count exactly once; zero units is rejected without a state change. The additive Runtime-v2 seam models session-scoped `CombatSnapshot` values and the frozen `end_turn` transition from generation 4/turn 2 to generation 5/turn 3 with a typed pure domain witness. Acceptance and pure domain settlement remain semantic evidence, not host execution.

Before producing a Runtime-v2 observation, use the checked projection (`TurnIndex::try_runtime_v2`, `Generation::try_runtime_v2`, or `RuntimeV2Observation::try_from`): turn index values above 1024 and generations above `9_007_199_254_740_991` are rejected with typed errors rather than silently clamped or wrapped.

### Example

This example validates one `use_budget` proposal and applies it. `validate` leaves the state unchanged; `apply` returns the next state.

```rust
use sts2_game_core::{Action, Generation, Identity, Phase, Request, State, validate};

let owner = Identity::new(7).expect("identity must be non-zero");
let state = State::new(owner, Generation::new(4), Phase::Open, 3);
let request = Request::new(owner, Generation::new(4), Action::UseBudget { units: 2 });

let accepted = validate(&state, &request).expect("request is valid");
let next = state.apply(&accepted).expect("accepted proposal applies");
assert_eq!(next.generation(), Generation::new(5));
assert_eq!(next.available_units(), 1);
```

### Combat calculations

The core also provides pure card-play validation and exact calculators for visible target domains, damage, energy, lethal status, and end-turn survival. A `BeliefState` is accepted only when its possible observations and positive weights are explicit; weighted results retain an `ExplicitBelief` estimate label. No calculator uses a visible seed to derive a future draw, intent, reward, map, or event outcome. Host legality and mutation remain game-mod responsibilities.

## Development

From the repository root, run the foundation commands in this order (from [`docs/TESTING.md`](docs/TESTING.md)):

```bash
cargo metadata --no-deps --format-version 1
cargo run --locked --package repo-policy -- --strict
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-targets --all-features
```

Also check the checksums of the copied protocol artifact:

```bash
(cd protocol-artifact/poc-v1 && sha256sum --check SHA256SUMS)
```

Passing local checks proves build/test behavior for this pure seam only; it does not establish host, transport, provider, or runtime claims. The full command list is in [`docs/TESTING.md`](docs/TESTING.md).

### Layout

- `crates/core/`: the `sts2-game-core` package, with deterministic tests in `crates/core/tests/`.
- `tools/repo-policy/`: the target-local Rust governance checker.
- `protocol-artifact/poc-v1/`: copied release-like protocol data, not implementation code.
- `schemas/` and `conformance/cases/`: protocol POC mirrors.
- `docs/`: product, architecture, testing, licensing and decision records.
- `.github/`: CI and dependency automation.

### Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) before changing the code. Organization links: [Organization guide](https://github.com/AI-Ascension/.github/blob/main/CONTRIBUTING.md) · [First tasks](https://ai-ascension.github.io/contributing.html)

## Notes

### Reserved areas

Reserved areas are `schemas/domain` and the root `tests` directory. `schemas/poc-v1.schema.json` and `conformance/cases/poc-v1.json` mirror protocol-owned data. They are not permission to create empty placeholder crates. The current target shape is documented in the [repository layout](docs/REPOSITORY_LAYOUT.md). The staged scope is recorded in the workspace planning corpus and is not a product dependency.

### Protocol artifact

The accepted sixth target supplies a release-like `poc-v1` artifact. This repository verifies a local copy of that artifact as data; it does not import protocol implementation modules or create a sibling path dependency.

### Evidence and provenance

No runtime, loader, game-host, process, transport, provider, or release claim is made here. Static documentation and governance-tool checks establish preparation only. Future compatibility evidence must be project-owned, deterministic, exact-versioned, and clearly labeled `confirmed`, `source-derived`, `proposed`, `inferred`, or `unverified`. Do not copy or retain proprietary game files or another implementation's source.

## License

Original core code and documentation are licensed under the MIT License. See [`LICENSE`](LICENSE) and the [licensing policy](docs/LICENSING.md). The MIT license covers only material the project can license. It does not grant rights to game binaries, data, art, music, trademarks, platform components, host assemblies, user saves, or external installations.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
