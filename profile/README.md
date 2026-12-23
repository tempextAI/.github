<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Tempext AI — Systems infrastructure and local-first developer tools" src="./assets/banner-dark.svg" width="100%">
</picture>

Tempext AI builds local-first developer tools and systems software in Rust. Public releases ship as standalone binaries and source crates with explicit user control and zero background telemetry.

### Open-Source Releases & Benchmarks

| Project | Latest / Live | License | Summary | Links |
| --- | --- | --- | --- | --- |
| [**wirepulse**](https://github.com/tempextAI/wirepulse) | [`v1.0.0`](https://github.com/tempextAI/wirepulse/releases/tag/v1.0.0) | `Apache-2.0` | Terminal internet speed and connection quality tool with explicit payload budgets, loaded latency, local SQLite history, and CI/SLA checks. | [Website & Docs](https://tempext.ai/wirepulse/) · [GitHub Releases](https://github.com/tempextAI/wirepulse/releases/tag/v1.0.0) · [crates.io](https://crates.io/crates/wirepulse) · [Homebrew Tap](https://github.com/tempextAI/homebrew-tap) · [Scoop Bucket](https://github.com/tempextAI/scoop-bucket) |
| [**sudoku-race**](https://github.com/tempextAI/sudoku-race) | [`v1.1.0`](https://github.com/tempextAI/sudoku-race/releases/tag/v1.1.0) | `Apache-2.0` (upstream Rattle) / `MIT` (Blood) / Tempext | Matched 5-engine Sudoku & Binary TLV systems benchmarks comparing Rattle (AnTT machine-checked proofs), Rust, C++23, Go, and Blood `v0.0.20` on the same native `x86_64-linux` container CPU, with Daily UTC scorecards and side-by-side source inspection. | [Live Benchmark](https://sudoku.tempext.ai/) · [GitHub Releases](https://github.com/tempextAI/sudoku-race/releases/tag/v1.1.0) · [Source & AnTT Proofs](https://github.com/tempextAI/sudoku-race) · [Measurements](https://github.com/tempextAI/sudoku-race/blob/main/rattle/examples/sudoku/MEASUREMENTS.md) |

### Package Channels

```sh
# macOS / Linux — Homebrew
brew install tempextAI/tap/wirepulse

# Any platform — cargo-binstall or pure-source headless CLI
cargo binstall wirepulse
cargo install wirepulse --locked --no-default-features
```

```powershell
# Windows — Scoop
scoop bucket add tempext https://github.com/tempextAI/scoop-bucket
scoop install tempext/wirepulse
```

### Release Posture

- **Checksum manifests:** Every tagged release publishes a unified `SHA256SUMS.txt` manifest alongside standalone archives for macOS, Linux (`musl` and `glibc`), Windows, and FreeBSD.
- **Notarized macOS binaries:** macOS release binaries and Universal DMGs are Developer ID signed and Apple notarized before publication.
- **Memory safety & license hygiene:** Application and engine crates enforce `#![forbid(unsafe_code)]`, pin zero copyleft-only dependencies, and preserve verbatim third-party notices.
- **Zero surprise network activity:** Tools never phone home, never embed update daemons, and never transfer test payloads without explicit invocation.

---

[tempext.ai](https://tempext.ai/) · [tempext.com](https://www.tempext.com) · [Security Policy](../SECURITY.md)
