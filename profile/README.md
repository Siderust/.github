<div align="center">
  <a href="https://siderust.org">
    <img src="https://raw.githubusercontent.com/Siderust/siderust.github.io/main/public/logo.webp" alt="Siderust logo" width="420">
  </a>

  <br>

  <h1>Siderust</h1>

  <p>
    <strong>Rust libraries for precise astronomy, astrodynamics, ephemerides, coordinate systems, and satellite engineering.</strong>
  </p>

  <p>
    Type-safe units. Explicit reference frames. Scientific time. Reproducible numerics.
  </p>

  <p>
    <a href="https://siderust.org"><img alt="Website" src="https://img.shields.io/badge/siderust.org-111827?style=flat-square&logo=firefox-browser&logoColor=white"></a>
    <a href="https://github.com/Siderust"><img alt="GitHub organization" src="https://img.shields.io/badge/GitHub-Siderust-111827?style=flat-square&logo=github&logoColor=white"></a>
    <a href="https://crates.io/search?q=siderust"><img alt="Crates.io" src="https://img.shields.io/badge/crates.io-packages-b7410e?style=flat-square&logo=rust&logoColor=white"></a>
    <a href="https://docs.rs/siderust"><img alt="docs.rs" src="https://img.shields.io/badge/docs.rs-siderust-0f172a?style=flat-square&logo=readthedocs&logoColor=white"></a>
    <a href="https://github.com/orgs/Siderust/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-1f2937?style=flat-square&logo=github&logoColor=white"></a>
  </p>
</div>

---

## What Siderust is

Siderust is an open-source scientific-computing ecosystem for people building orbit-analysis tools, observatory software, satellite workflows, simulations, and research pipelines in Rust.

The stack is designed around one constraint: **scientific meaning should be visible in code**. Units, epochs, time scales, reference frames, centers, and coordinate semantics are modeled explicitly instead of being carried as comments beside raw floating-point values.

<table>
<tr>
<td width="33%"><strong>Compile-time intent</strong><br>Quantities, frames, centers, and time concepts are represented by types wherever practical.</td>
<td width="33%"><strong>Composable crates</strong><br>Numerics, quantities, time, geometry, and astronomy are split into focused libraries.</td>
<td width="33%"><strong>Rust source of truth</strong><br>C++, JavaScript, and future bindings adapt the Rust model instead of reimplementing it.</td>
</tr>
</table>

---

## Ecosystem

| Project | Role | Links |
|---|---|---|
| `siderust` | Astronomy, ephemerides, observation workflows, coordinate transforms, altitude searches, and satellite-facing APIs. | [repo](https://github.com/Siderust/siderust) · [docs](https://docs.rs/siderust) · [crate](https://crates.io/crates/siderust) |
| `qtty` | Unit-safe physical quantities, dimensions, conversions, and constants. | [repo](https://github.com/Siderust/qtty) · [docs](https://docs.rs/qtty) · [crate](https://crates.io/crates/qtty) |
| `affn` | Affine geometry with typed reference frames, centers, vectors, positions, rotations, translations, and isometries. | [repo](https://github.com/Siderust/affn) · [docs](https://docs.rs/affn) · [crate](https://crates.io/crates/affn) |
| `tempoch` | Scientific time primitives: epochs, durations, Julian dates, MJD, UTC, TAI, GPS, and related conversions. | [repo](https://github.com/Siderust/tempoch) · [docs](https://docs.rs/tempoch) · [crate](https://crates.io/crates/tempoch) |
| `keplerian` | Domain-neutral two-body dynamics, anomaly solvers, conic elements, propagation, Lambert solving, and transfer helpers. | [repo](https://github.com/Siderust/keplerian) |
| `cheby` | Chebyshev interpolation, approximation, series evaluation, quadrature, and spectral numerical primitives. | [repo](https://github.com/Siderust/cheby) · [docs](https://docs.rs/cheby) · [crate](https://crates.io/crates/cheby) |

### Bindings and front-ends

| Language | Projects |
|---|---|
| C++ | [`siderust-cpp`](https://github.com/Siderust/siderust-cpp), [`qtty-cpp`](https://github.com/Siderust/qtty-cpp), [`tempoch-cpp`](https://github.com/Siderust/tempoch-cpp) |
| JavaScript / WASM | [`siderust-js`](https://github.com/Siderust/siderust-js), [`qtty-js`](https://github.com/Siderust/qtty-js), [`tempoch-js`](https://github.com/Siderust/tempoch-js) |

---

## Architecture

```text
                                 siderust
          astronomy · ephemerides · observatories · satellites · POD
                                     │
       ┌─────────────────────────────┼─────────────────────────────┐
       │                             │                             │
    tempoch                        affn                       keplerian
 scientific time            typed affine geometry          two-body dynamics
       │                             │                             │
       └─────────────────────────────┴─────────────┬───────────────┘
                                                   │
                                                 qtty
                                  physical quantities · units · dimensions

                                  cheby
                    interpolation · approximation · spectral numerics
```

The foundational crates are intentionally reusable outside astronomy. The main `siderust` crate assembles them into higher-level workflows for real observation and orbit work.

---

## What it is built for

<table>
<tr>
<td width="50%">

### Astronomy and observation

- apparent positions and ephemeris-backed workflows
- topocentric geometry
- altitude and horizon searches
- Sun, Moon, planet, asteroid, comet, and star computations
- observatory and ground-station tooling

</td>
<td width="50%">

### Orbit and satellite engineering

- frame-aware state handling
- Keplerian propagation and transfer searches
- satellite pass analysis
- TLE/SGP4-oriented workflows
- precise-orbit-determination research infrastructure

</td>
</tr>
</table>

---

## Install

```bash
cargo add siderust
```

For the lower-level building blocks:

```bash
cargo add qtty affn tempoch cheby
```

Use explicit versions for production systems and review feature flags in each repository before deploying binaries that depend on runtime datasets or optional backends.

---

## Small example

```rust
use qtty::{Kilometer, Second};

let radius = Kilometer::new(7_000.0);
let dt = Second::new(60.0);
let speed = radius / dt;

println!("{}", speed);
```

The point is not syntax decoration. The point is making invalid scientific states harder to express.

---

## Benchmarks, validation, and documentation

Siderust publishes project documentation and public benchmark pages through the organization site.

- Website: <https://siderust.org>
- Projects: <https://siderust.org/en/projects/>
- Benchmarks: <https://siderust.org/en/benchmarks/>
- Main docs: <https://docs.rs/siderust>
- Discussions: <https://github.com/orgs/Siderust/discussions>

---

## Engineering principles

1. **Make units explicit.** Avoid APIs that rely on caller memory for meters vs. kilometers or degrees vs. radians.
2. **Make frames explicit.** Coordinate-heavy code should not silently mix inertial, body-fixed, topocentric, geocentric, and heliocentric semantics.
3. **Make time explicit.** Epochs, durations, calendars, and time scales need names and types, not anonymous `f64`s.
4. **Keep boundaries clean.** Foundational crates should remain useful outside the main astronomy stack.
5. **Measure performance honestly.** Benchmark scenarios should be reproducible, documented, and tied to validation data.

---

## Contributing

Useful contributions usually fall into one of these categories:

- reference validation against authoritative datasets,
- numerical accuracy and performance improvements,
- clearer examples and API documentation,
- benchmark coverage,
- C++/JavaScript binding parity,
- packaging, release, and deployment reliability,
- reproducible scientific workflows.

For Rust repositories, start with the usual checks:

```bash
cargo fmt --all
cargo test --all-targets
cargo clippy --all-targets -- -D warnings
```

For C++ and JavaScript repositories, follow the repository-specific build and test instructions.

---

## Licensing

Licensing is repository-specific. Each repository’s `LICENSE` file is authoritative.

Some repositories are permissively licensed, while core astronomy and satellite-mechanics components may use stronger copyleft terms. Review the target repository before using Siderust in proprietary or closed-source systems.

---

<div align="center">
  <sub>
    Siderust keeps scientific software explicit: units, frames, time, data, and assumptions.
  </sub>
</div>
