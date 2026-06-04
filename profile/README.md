<div align="center">
  <a href="https://siderust.org">
    <img src="https://raw.githubusercontent.com/Siderust/siderust.github.io/main/public/logo.webp" alt="Siderust" width="680">
  </a>

  <h1>Siderust</h1>

  <p><strong>Mission-grade astronomy and orbit analysis in Rust.</strong></p>

  <p>
    Type-safe units · explicit reference frames · scientific time · reproducible numerics
  </p>

  <p>
    <a href="https://siderust.org"><img alt="Website" src="https://img.shields.io/badge/website-siderust.org-f97316?style=for-the-badge"></a>
    <a href="https://github.com/Siderust"><img alt="GitHub organization" src="https://img.shields.io/badge/github-Siderust-111827?style=for-the-badge&logo=github"></a>
    <a href="https://crates.io/search?q=siderust"><img alt="Crates.io" src="https://img.shields.io/badge/crates.io-packages-b7410e?style=for-the-badge&logo=rust"></a>
    <a href="https://docs.rs/siderust"><img alt="docs.rs" src="https://img.shields.io/badge/docs.rs-siderust-0f172a?style=for-the-badge&logo=docs.rs"></a>
  </p>
</div>

---

## What Siderust is

Siderust is a scientific-computing ecosystem for astronomy, astrodynamics, ephemerides, observatory tooling, satellite workflows, and reproducible research pipelines.

The project is built around one rule: **scientific meaning should be visible in code**. Units, epochs, time scales, reference frames, centers, and coordinate semantics are modeled explicitly instead of being carried as comments beside raw floating-point values.

<table>
<tr>
<td width="33%" valign="top">

### Typed physics

Physical quantities use unit-aware types, so code can distinguish kilometers, meters, seconds, Julian dates, degrees, radians, optical depth, airmass, albedo, and other domain values.

</td>
<td width="33%" valign="top">

### Frame-aware geometry

Coordinates carry their center and frame in the type system. Geocentric, heliocentric, inertial, Earth-fixed, topocentric, and mission frames are not anonymous vectors.

</td>
<td width="33%" valign="top">

### Orbit-ready numerics

Ephemerides, altitude windows, Moon/Sun events, Keplerian tools, Lambert transfers, SGP4-oriented workflows, and POD experiments live in one coherent stack.

</td>
</tr>
</table>

---

## A first calculation

Compute Mars' position from a real UTC epoch and keep the time-scale conversion explicit:

```bash
cargo add siderust chrono
```

```rust
use chrono::prelude::*;
use siderust::{
    bodies::Mars,
    time::{JD, JulianDate, TT, Time, UTC},
};

fn main() {
    let epoch: JulianDate = Time::<UTC>::from_chrono(Utc::now())
        .to::<TT>()
        .to::<JD>();

    let mars = Mars::vsop87e(epoch);

    println!("{mars:?}");
}
```

The important part is not the syntax. It is the contract: the epoch has a time scale, the result is a typed astronomical state, and downstream code does not have to guess what a bare `f64` means.

---

## Run something more concrete

```bash
# Night and twilight windows for an observing site
cargo run --example 06_night_events

# Visibility of Sirius under altitude + azimuth constraints
cargo run --example 09_star_observability

# Heliocentric Earth → Mars Lambert transfer
cargo run --example 16_lambert_earth_to_mars

# TLE / SGP4-oriented satellite propagation example
cargo run --example 17_sgp4_from_tle
```

---

## Ecosystem

| Project | Role | Links |
|---|---|---|
| `siderust` | Astronomy, ephemerides, observation workflows, coordinate transforms, event searches, and satellite-facing APIs. | [repo](https://github.com/Siderust/siderust) · [docs](https://docs.rs/siderust) · [crate](https://crates.io/crates/siderust) |
| `qtty` | Unit-safe physical quantities, dimensions, conversions, and constants. | [repo](https://github.com/Siderust/qtty) · [docs](https://docs.rs/qtty) · [crate](https://crates.io/crates/qtty) |
| `affn` | Affine geometry with typed reference frames, centers, vectors, positions, rotations, translations, and isometries. | [repo](https://github.com/Siderust/affn) · [docs](https://docs.rs/affn) · [crate](https://crates.io/crates/affn) |
| `tempoch` | Scientific time primitives: epochs, durations, Julian dates, MJD, UTC, TAI, GPS, TT, and related conversions. | [repo](https://github.com/Siderust/tempoch) · [docs](https://docs.rs/tempoch) · [crate](https://crates.io/crates/tempoch) |
| `keplerian` | Two-body dynamics, orbital elements, anomaly solvers, propagation, Lambert solving, and transfer helpers. | [repo](https://github.com/Siderust/keplerian) |
| `cheby` | Chebyshev interpolation, approximation, series evaluation, quadrature, and spectral numerical primitives. | [repo](https://github.com/Siderust/cheby) · [docs](https://docs.rs/cheby) · [crate](https://crates.io/crates/cheby) |
| `principia` | Dynamics and force-model primitives. | [repo](https://github.com/Siderust/principia) |
| `optica` | Photometry and optics primitives. | [repo](https://github.com/Siderust/optica) |
| `siderust-archive` | Scientific datasets, manifests, checksums, provenance, and generated coefficient snapshots. | [repo](https://github.com/Siderust/siderust-archive) |

### Bindings and front-ends

| Language | Projects |
|---|---|
| C++ | [`siderust-cpp`](https://github.com/Siderust/siderust-cpp), [`qtty-cpp`](https://github.com/Siderust/qtty-cpp), [`tempoch-cpp`](https://github.com/Siderust/tempoch-cpp) |
| Python | [`siderust-py`](https://github.com/Siderust/siderust-py), [`qtty-py`](https://github.com/Siderust/qtty-py), [`tempoch-py`](https://github.com/Siderust/tempoch-py) |
| JavaScript / WASM | [`siderust-js`](https://github.com/Siderust/siderust-js), [`qtty-js`](https://github.com/Siderust/qtty-js), [`tempoch-js`](https://github.com/Siderust/tempoch-js) |

---

## How the stack fits together

```text
siderust
  astronomy · ephemerides · observations · events · satellites · POD

  uses:
    tempoch           time scales, epochs, calendars, durations
    qtty              units, dimensions, conversions, constants
    affn              typed frames, centers, vectors, transforms
    keplerian         conics, propagation, Lambert transfers
    cheby             interpolation and spectral numerical primitives
    principia         dynamics and force-model building blocks
    optica            photometry and atmospheric/optical primitives
    siderust-archive  datasets, manifests, checksums, provenance
```

---

## Built for

<table>
<tr>
<td width="33%" valign="top">

### Astronomy

- Ephemeris-backed workflows
- Apparent positions
- Sun, Moon, planets, stars
- Altitude, azimuth, twilight, and observability windows
- Observatory and ground-station tooling

</td>
<td width="33%" valign="top">

### Satellite engineering

- Typed state vectors
- Frame-aware transformations
- Keplerian propagation
- TLE / SGP4 workflows
- Pass analysis and mission geometry

</td>
<td width="33%" valign="top">

### Research infrastructure

- Reproducible datasets
- Validation-oriented examples
- Benchmarkable kernels
- Rust-first APIs
- C++, Python, and WASM front-ends

</td>
</tr>
</table>

---

## Documentation and resources

| Resource | Link |
|---|---|
| Website | [siderust.org](https://siderust.org) |
| Project index | [siderust.org/en/projects](https://siderust.org/en/projects/) |
| Benchmarks | [siderust.org/en/benchmarks](https://siderust.org/en/benchmarks/) |
| Main Rust docs | [docs.rs/siderust](https://docs.rs/siderust) |
| Rust packages | [crates.io search](https://crates.io/search?q=siderust) |
| Discussions | [GitHub Discussions](https://github.com/orgs/Siderust/discussions) |

---

## Engineering principles

1. **Make units explicit.** Avoid APIs that rely on caller memory for meters vs. kilometers or degrees vs. radians.
2. **Make frames explicit.** Coordinate-heavy code should not silently mix inertial, body-fixed, topocentric, geocentric, and heliocentric semantics.
3. **Make time explicit.** Epochs, durations, calendars, and time scales need names and types.
4. **Keep boundaries clean.** Foundational crates should remain useful outside the main astronomy stack.
5. **Measure performance honestly.** Benchmarks should be reproducible, documented, and tied to validation data.

---

## Contributing

Useful contributions include reference validation, numerical accuracy work, performance improvements, clearer examples, binding parity, packaging, reproducible datasets, and benchmark coverage.

For Rust repositories, start with:

```bash
cargo fmt --all
cargo test --all-targets
cargo clippy --all-targets -- -D warnings
```

For C++, Python, and JavaScript repositories, follow the build instructions in each repository.

---

## Licensing

Licensing is repository-specific. Each repository's `LICENSE` file is authoritative.

Some packages are permissively licensed, while core astronomy and satellite-mechanics components may use stronger copyleft terms. Review the target repository before using Siderust in proprietary or closed-source systems.

---

<div align="center">
  <strong>Siderust keeps scientific software explicit:</strong><br>
  units, frames, time, data, assumptions.
</div>