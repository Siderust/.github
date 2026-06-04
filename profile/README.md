<h2 align="center" style="font-size: 2.5rem; margin: 1rem 0;"><strong>Precision astronomy & orbit-analysis libraries in Rust.</strong></h2>

<p align="center">
  Ephemerides · Time scales · Typed frames · Units · Orbit workflows · Satellite engineering
</p>

<p align="center">
  <a href="https://siderust.org/en/"><strong>Website</strong></a>
  ·
  <a href="https://docs.rs/siderust"><strong>Docs</strong></a>
  ·
  <a href="https://github.com/Siderust/siderust/tree/main/examples"><strong>Examples</strong></a>
  ·
  <a href="https://siderust.org/en/benchmarks/"><strong>Benchmarks</strong></a>
  ·
  <a href="https://github.com/orgs/Siderust/discussions"><strong>Discussions</strong></a>
</p>

<p align="center">
  <a href="https://github.com/Siderust/siderust"><img alt="Core repository" src="https://img.shields.io/badge/core-siderust-111111?style=flat-square&logo=github"></a>
  <a href="https://crates.io/crates/siderust"><img alt="Crates.io" src="https://img.shields.io/crates/v/siderust?style=flat-square&logo=rust"></a>
  <a href="https://docs.rs/siderust"><img alt="docs.rs" src="https://img.shields.io/docsrs/siderust?style=flat-square&logo=docs.rs"></a>
  <a href="https://github.com/Siderust/siderust"><img alt="Rust" src="https://img.shields.io/badge/language-Rust-orange?style=flat-square&logo=rust"></a>
</p>

---

Siderust is an open-source scientific-computing ecosystem for people building **astronomy**, **astrodynamics**, **observation planning**, **satellite**, and **mission-analysis** software.

The design goal is simple: scientific meaning should be visible in code. Units, time scales, reference frames, coordinate centers, and physical models are first-class concepts instead of comments attached to raw floating-point values.

<table>
<tr>
<td width="33%" valign="top">

### Typed science

Physical quantities, epochs, frames, centers, and coordinate semantics are encoded in APIs wherever practical.

</td>
<td width="33%" valign="top">

### Research workflows

Solar-system ephemerides, observing windows, coordinate transforms, lunar properties, time scales, and orbit examples.

</td>
<td width="33%" valign="top">

### Systems-ready Rust

Composable crates, explicit features, reproducible examples, and bindings planned around a Rust source of truth.

</td>
</tr>
</table>

## Small taste

Compute Mars barycentric ecliptic coordinates through the Siderust planetary model:

```rust
use chrono::prelude::*;
use siderust::{
    bodies::Mars,
    time::{JulianDate, JD, TT, Time, UTC},
};
// or use siderust::prelude::*;

fn main() {
    // UTC now → Terrestrial Time → Julian Date
    let jd: JulianDate = Time::<UTC>::from_chrono(Utc::now())
        .to::<TT>()
        .to::<JD>();

    // VSOP87E: barycentric ecliptic rectangular coordinates, J2000 frame.
    let mars = Mars::vsop87e(jd);

    println!("Mars · VSOP87E · barycentric ecliptic J2000");
    println!("{}", mars.position);
}
```

This is the core idea: the code carries the scientific context — body, epoch, time scale, ephemeris model, and output quantity — instead of hiding it behind anonymous `f64`s.

## Run something real

```bash
cargo new siderust-tour
cd siderust-tour
cargo add siderust chrono
```

Paste the example above into `src/main.rs`, then run:

```bash
cargo run
```

Or clone the main repository and run the curated examples:

```bash
git clone https://github.com/Siderust/siderust.git
cd siderust

cargo run --example 08_solar_system
cargo run --example 09_star_observability
cargo run --example 16_lambert_earth_to_mars
cargo run --example 17_sgp4_from_tle
```

The examples cover typed coordinates, frame and center transforms, observing windows, Moon properties, solar-system positions, time periods, runtime ephemerides, orbit models, Lambert transfer, SGP4/TLE, and POD-oriented workflows.

## Ecosystem

<table>
<tr>
<td width="50%" valign="top">

### Core Rust crates

| Project | Purpose |
|---|---|
| [`siderust`](https://github.com/Siderust/siderust) | Astronomy, ephemerides, observation workflows, coordinate transforms, and satellite-facing APIs. |
| [`qtty`](https://github.com/Siderust/qtty) | Unit-safe physical quantities, dimensions, conversions, and constants. |
| [`affn`](https://github.com/Siderust/affn) | Affine geometry with typed reference frames, centers, vectors, positions, and transforms. |
| [`tempoch`](https://github.com/Siderust/tempoch) | Scientific time primitives: epochs, durations, Julian dates, MJD, UTC, TAI, GPS, and conversions. |
| [`keplerian`](https://github.com/Siderust/keplerian) | Two-body dynamics, conic elements, propagation, anomaly solving, and transfer helpers. |
| [`principia`](https://github.com/Siderust/principia) | Typed Newtonian numerical dynamics, acceleration models, integrators, variational equations, covariance, and gravity-field kernels. |
| [`optica`](https://github.com/Siderust/optica) | Participating-media and optics foundations: typed rays, optical coefficients, phase functions, spectra, and optical-depth integration. |
| [`cheby`](https://github.com/Siderust/cheby) | Chebyshev interpolation, approximation, series evaluation, and numerical primitives. |

</td>
<td width="50%" valign="top">

### Bindings and front-ends

| Language | Projects |
|---|---|
| C++ | [`siderust-cpp`](https://github.com/Siderust/siderust-cpp), [`qtty-cpp`](https://github.com/Siderust/qtty-cpp), [`tempoch-cpp`](https://github.com/Siderust/tempoch-cpp) |
| Python | [`siderust-py`](https://github.com/Siderust/siderust-py), [`qtty-py`](https://github.com/Siderust/qtty-py), [`tempoch-py`](https://github.com/Siderust/tempoch-py) |
| JavaScript / WASM | [`siderust-js`](https://github.com/Siderust/siderust-js), [`qtty-js`](https://github.com/Siderust/qtty-js), [`tempoch-js`](https://github.com/Siderust/tempoch-js) |
| Benchmarks | [`benches`](https://github.com/Siderust/benches) |
| Website | [`siderust.github.io`](https://github.com/Siderust/siderust.github.io) |

</td>
</tr>
</table>

## How the pieces fit

```text
siderust
  astronomy · ephemerides · observations · satellites

  uses
  ├─ tempoch      scientific time, epochs, calendars, durations
  ├─ affn         typed frames, centers, positions, vectors, transforms
  ├─ keplerian    elements, propagation, conics, transfers
  ├─ principia    numerical dynamics, propagation, gravity-field kernels
  ├─ optica       rays, optical coefficients, spectra, optical depth
  ├─ qtty         units, dimensions, conversions, constants
  └─ cheby        interpolation, approximation, spectral numerics
```

The foundational crates are intentionally useful outside astronomy. `siderust` assembles them into higher-level workflows for observation, ephemeris, and orbit analysis.

## Built for

<table>
<tr>
<td width="50%" valign="top">

### Astronomy and observation

- apparent positions and ephemeris-backed workflows
- topocentric geometry
- altitude, azimuth, and horizon searches
- Sun, Moon, planet, asteroid, comet, and star computations
- observatory and ground-station tooling

</td>
<td width="50%" valign="top">

### Orbit and satellite engineering

- frame-aware state handling
- Keplerian propagation and transfer searches
- TLE/SGP4-oriented workflows
- satellite pass analysis
- precise-orbit-determination research infrastructure

</td>
</tr>
</table>

## Engineering principles

- **Make units explicit.** Avoid APIs that rely on caller memory for meters vs. kilometers or degrees vs. radians.
- **Make frames explicit.** Coordinate-heavy code should not silently mix inertial, body-fixed, topocentric, geocentric, and heliocentric semantics.
- **Make time explicit.** Epochs, durations, calendars, and time scales need names and types, not anonymous numbers.
- **Keep crates composable.** Foundational crates should remain focused and reusable.
- **Measure honestly.** Benchmarks and validation should be reproducible, documented, and tied to clear scenarios.

## Install

```bash
cargo add siderust
```

For lower-level building blocks:

```bash
cargo add qtty affn tempoch cheby
```

For production systems, pin explicit versions and review each repository's feature flags, runtime-data requirements, and license before deployment.

## Contributing

Useful contributions usually fall into one of these areas:

- reference validation against authoritative datasets;
- numerical accuracy and performance improvements;
- clearer examples and API documentation;
- benchmark coverage and reproducibility;
- C++, Python, and JavaScript binding parity;
- packaging, release, and deployment reliability;
- scientific workflows that can be reproduced end to end.

For Rust repositories, start with the usual checks:

```bash
cargo fmt --all
cargo test --all-targets
cargo clippy --all-targets -- -D warnings
```

Repository-specific instructions take precedence when a project defines additional validation, feature, data, or binding requirements.

## License

Licensing is repository-specific. Each repository's `LICENSE` file is authoritative.

Some crates are permissively licensed, while core astronomy and satellite-mechanics components may use stronger copyleft terms. Review the target repository before using Siderust in proprietary or closed-source systems.

---

<p align="center">
  <strong>Precision-first astrodynamics for Rust systems that cannot afford silent unit, frame, or time-scale mistakes.</strong>
</p>
