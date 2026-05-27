# ZPE-IoT

> Product-page mirror for `/encoding/ZPE-IoT/`.
> Live public repo: [Zer0pa/ZPE-IoT](https://github.com/Zer0pa/ZPE-IoT).
> GitHub Markdown cannot reproduce the website typography, CSS, JavaScript, scroll behavior, or live bento layout; this README translates the product page into GitHub-safe Markdown evidence blocks.

## 0. Install / Developer Commands

The product page is the positioning authority. This section is the only retained developer-surface material from the previous root README.

```bash
Deterministic sensor-stream encoding. Delta-threshold packet surface with retained release preflight evidence and deferred publish caveat. Install from PyPI: `pip install zpe-iot
- Rust core passes `cargo test --release` and `cargo clippy -D warnings` on every push (CI job: `rust_tests`)
- Python package installs as editable wheel and passes pytest matrix on Ubuntu and macOS for CPython 3.10–3.12 (CI job: `python_tests`)
git clone https://github.com/Zer0pa/ZPE-IoT zpe-iot
python -m pip install -e './python[dev]'
cargo test --manifest-path core/Cargo.toml --release
python -m pytest python/tests -v
```

## Product Page Mirror

**Product-page title:** ZPE-IoT · Bounded-lossy telemetry codec · 6.83× across DS-01..DS-10 · Zer0pa

**Product-page description:** ZPE-IoT · deterministic bounded-lossy telemetry compression · 6.83× mean across DS-01..DS-10, 10/10 wins vs zstd 2.87× · DS-12 comparator win disclosed · PyPI v0.1.1 stale pending release

### Hero Translation

> 00 · ZPE-IoT · TELEMETRY CODECPUBLIC REPO · STALE PYPI Reading the shape of telemetry. A codec that reads the shape of sensor streams · zpe-iot 0.1.1 · PyPI · github.com/Zer0pa/ZPE-IoT An accelerometer on a robot arm traces a smooth curve. A GPS tag follows a path. A pressure sensor rises and falls on a schedule. General compressors don't see any of that — they treat sensor data as bytes. ZPE-IoT reads the shape underneath: 6.83× mean compression across ten real sensor datasets, ten wins out of ten against zstd's 2.87×. DS-12 stays on the page too — zstd 5957× to our 120× — disclosed and named.

## Positioning

| Field | Value |
| --- | --- |
| Section | encoding |
| Product route | /encoding/ZPE-IoT/ |
| Live public repository | https://github.com/Zer0pa/ZPE-IoT |
| Repo identity used here | ZPE-IoT |
| Website display identity | ZPE-IoT |
| Verdict | PARTIAL |
| Posture | always_in_beta |
| Headline metric | COMPRESSION: 6.83× mean. ZPE-IoT canonical authority surface; useful now, improving continuously. |
| Honest blocker | Production protocol bridge (MQTT/Kafka/SparkplugB) is not yet shipped — that is the active engineering focus for the next workstream; DS-12 honest competitor win remains under investigation; no CI-backed claim about live PyPI publication state. |
| Mechanics asset from product page | IOT.gif |

## Key Metrics

| Metric | Value | Baseline |
| --- | --- | --- |
| COMPRESSION | 6.83× mean | vs zstd 2.87× (DS-01..DS-10) |
| E1_WINS | 10 / 10 | vs zstd, lz4, zlib, gorilla |
| DS04_HIGH_ENTROPY | 7.16× | vs zstd 1.05× (UCI HAR body_acc_x) |
| LATENCY_NATIVE | 0.031 ms mean | 256-sample window, Rust layer |

## Proof Anchors

| Path | State |
| --- | --- |
| proofs/artifacts/public_benchmarks/INDEX.json | VERIFIED |
| proofs/artifacts/public_benchmarks/DS-04.json | VERIFIED |
| proofs/artifacts/public_benchmarks/DS-07.json | VERIFIED |
| proofs/artifacts/public_benchmarks/DS-12.json | VERIFIED |
| validation/results/bench_summary_E1_real_public_20260321T225305.json | VERIFIED |
| validation/results/dt_results_20260321T225304.json | VERIFIED |

## What We Prove

- Rust core passes `cargo test --release` and `cargo clippy -D warnings` on every push (CI job: `rust_tests`)
- Python package installs as editable wheel and passes pytest matrix on Ubuntu and macOS for CPython 3.10–3.12 (CI job: `python_tests`)
- 27 deterministic tests (DT-01..DT-27) pass under strict-gate mode — no mandatory SKIP tolerated (CI job: `strict_dt_smoke`)
- E1 benchmark surface: 10/10 wins vs zstd, lz4, zlib, gorilla on DS-01..DS-10 — committed receipt sanity checked by CI (CI job: `benchmark_sanity`)
- Dataset manifest provenance and transformation hashes verified for DS-01..DS-10 and DS-12; DS-11 remains explicitly BLOCKED (CI job: `provenance_smoke`)
- DT-18 strict-gate enforcement: mandatory-SKIP paths reject in strict mode, allow in relaxed mode
- Security scan and release-manifest generation scripts pass clean (CI job: `security_scan`)
- Source workflow: `.github/workflows/ci.yml`

## What We Do Not Claim

- no universal compressor dominance
- no lossless reconstruction
- no production protocol bridge beyond the published package surface
- no CI-backed claim about live PyPI publication state
- no CI-backed claim that the raw public dataset mirror is present on every clean checkout

## Blockers / Failures

> Production protocol bridge (MQTT/Kafka/SparkplugB) is not yet shipped — that is the active engineering focus for the next workstream; DS-12 honest competitor win remains under investigation; no CI-backed claim about live PyPI publication state.

## Verification Surface

| Code | Check | Verdict |
| --- | --- | --- |
| DT-01 | Fidelity Gate — NRMSE within bounds across DS-01..DS-08 | PASS |
| DT-02 | Compression Floor — min CR ≥ 6.15× across DS-01..DS-10 | PASS |
| DT-03 | Determinism — 10,000 seeds bit-identical | PASS |
| DT-04 | Noise Robustness — NRMSE within limit under injected noise | PASS |
| DT-05 | Pathological Inputs — all-zeros, all-ones, NaN, Inf, step handled | PASS |
| DT-06 | RAM Budget — .data + .bss = 0 bytes | PASS |
| DT-07 | Latch Freedom — 10M samples encoded in 0.30 s | PASS |
| DT-09 | Latency — native 0.031 ms mean / 0.035 ms p99 | PASS |
| DT-11 | Cross-Platform Parity — 100 vectors bit-identical Ubuntu/macOS | PASS |
| DT-12 | Preset Coverage — 9 presets, all CR ≥ 6.24×, all NRMSE in bound | PASS |
| DT-14 | CRC Detection — 100% (150/150) | PASS |
| DT-16 | Benchmark Regression — degradation vs baseline within threshold | PASS |
| DT-17 | Provenance Integrity — DS-01..DS-10, DS-12 verified; DS-11 BLOCKED declared | PASS |
| DT-18 | Strict Gate Enforcement — mandatory SKIP rejected in strict mode | PASS |

## License

| Field | Value |
| --- | --- |
| License | SAL-7.0 |
| Authority source | proofs/artifacts/public_benchmarks/INDEX.json |

## Upcoming Workstreams

| Category | Summary |
| --- | --- |
| Active Engineering | Production protocol bridge — pick one of MQTT, Kafka, or SparkplugB; ship a thin adapter (encoder reads from broker → emits zpe-iot frames → decoder publishes back). Single SDK→deployment unlock. |
| Research-Deferred — Investigation Underway | DS-12 loss diagnosis — profile what about DS-12 made it lose; decide whether it is a bounded-corpus exclusion (announce) or a primitive gap (close). |

## Related Repos

No related repos are declared on the product page frontmatter.

<details>
<summary>Full Visible Product-Page Bento Translation</summary>

This section preserves the product page cells as Markdown text blocks. It intentionally omits shared site navigation, footer chrome, CSS, and scripts.

### Bento Cell 1

> 00 · ZPE-IoT · TELEMETRY CODECPUBLIC REPO · STALE PYPI Reading the shape of telemetry. A codec that reads the shape of sensor streams · zpe-iot 0.1.1 · PyPI · github.com/Zer0pa/ZPE-IoT An accelerometer on a robot arm traces a smooth curve. A GPS tag follows a path. A pressure sensor rises and falls on a schedule. General compressors don't see any of that — they treat sensor data as bytes. ZPE-IoT reads the shape underneath: 6.83× mean compression across ten real sensor datasets, ten wins out of ten against zstd's 2.87×. DS-12 stays on the page too — zstd 5957× to our 120× — disclosed and named.

### Bento Cell 2

> 01 · THE GAPBYTES, NOT SIGNALS Sensor streams carry a shape. General-purpose codecs see only bytes — they don't read it.

### Bento Cell 3

> 02 · MARKETSADJACENT FORECASTS IoT analytics'30 · $84.2B Sensor market'30 · $426.2B Industrial IoT'30 · $110.6B Edge telemetry software'30 · $18.4B Connected devices'31 · $1,567.0B Adjacent forecasts; ZPE-IoT is the encoding layer beneath sensor scale, not an IoT platform claim.

### Bento Cell 4

> 03 · VALUE $426.2B The 2030 sensor market; deterministic telemetry encoding is a quieter infrastructure layer beneath it.

### Bento Cell 5

> 04 · INSIGHT Sensor data has a shape. A codec can read it.

### Bento Cell 6

> 05.1 · CURRENT TECHBYTES, NOT SIGNALS Sensor telemetry moves through MQTT, Kafka, or SparkplugB and gets squeezed by zstd or gzip on the way. Lossless baselines see bytes — not the smooth curve of an accelerometer, the arc of a GPS path, or the rhythm of pressure.

### Bento Cell 7

> 05.2 · OUR TECHREAD THE SHAPE ZPE-IoT reads the signal type — accelerometer, GPS, pressure, voltage — and encodes around its shape. The codec is bounded-lossy: it keeps what matters in a smooth trajectory and discards the rest. 6.83× mean compression across ten real sensor datasets. Ten wins out of ten against zstd's 2.87× baseline.

### Bento Cell 8

> 05.3 · BENCHMARKSREAL SENSOR DATA E1 wins10 / 10DS-01..DS-10 Mean CR6.83×vs zstd 2.87× Strict DT27 / 27tests, not bridge proof DS-12disclosedcompetitor win DS-04 ZPE7.16× DS-07 ZPE6.98× DS-12 zstd5957× Bars: ZPE wins DS-04 and DS-07; DS-12 competitor win disclosed beside them.

### Bento Cell 9

> 06 · MEASUREMENTWIN SURFACE + DS-12 Ten datasets carry the wins. DS-12 sits beside them.

### Bento Cell 10

> 06.1 · COMPARATIVE PERFORMANCE · SENSOR TELEMETRY ZPE-IoT mean6.83× zstd mean2.87× ZPE-IoT · DS-12120.47× zstd · DS-125957.82× Bounded-lossy ZPE-IoT against lossless baselines on accelerometer, GPS, pressure, and voltage telemetry — DS-01..DS-10. DS-12 competitor win disclosed alongside on an independent scale. DT-01..DT-27 determinism verified. Source: proofs/benchmark/.

### Bento Cell 11

> 07 · KEY METRICSMEASURED RESULTS

### Bento Cell 12

> 07.1 · E1 WINS 10 / 10 DS-01..DS-10 · ten real sensor datasets

### Bento Cell 13

> 07.2 · MEAN CR 6.83× vs zstd 2.87× · DS-01..DS-10 mean

### Bento Cell 14

> 07.3 · STRICT DT 27 / 27 DT-01..DT-27 · 27 strict tests pass

### Bento Cell 15

> 07.4 · DS-12 BOUNDARY disclosed zstd 5957× · ZPE 120× · competitor win

### Bento Cell 16

> 07.5 · RELEASE v0.1.1 PyPI 0.1.1 · stale pending release

### Bento Cell 17

> 08 · DETERMINISMWHAT THE CODEC COMMITS The codec commits what it can read. DS-12 proves the limit.

### Bento Cell 18

> 08.1 · WHAT DETERMINISTIC MEANSCODEC SURFACE ONLY ZPE-IoT commits deterministic encode/decode tests for the codec surface — not broker transport or downstream IoT-stack behaviour. DT-03 verifies 10,000-seed determinism, DT-11 verifies cross-platform parity, and DT-09 holds 0.031 ms native encode latency. DS-12 is a different question. On that dataset a competitor codec reads the shape better: zstd reaches 5957× and ZPE-IoT reaches 120×. The win surface stays DS-01..DS-10, with DS-12 disclosed outside it on every page that reports the numbers.

### Bento Cell 19

> 08.2 · HONEST BLOCKER Honest Blocker · DS-12 is a transparent competitor win — zstd 5957.82× against ZPE-IoT 120.47×. DS-11 is blocked. PyPI 0.1.1 sits stale pending the next release. No production MQTT, Kafka, or SparkplugB bridge is claimed yet — only the codec itself ships.

### Bento Cell 20

> 09 WHEN TELEMETRY KEEPS ITS SHAPE.

### Bento Cell 21

> 09.1 · THE AMBITION The ambition is sensor transport that understands what it carries. An engineer running a fleet of accelerometers, GPS tags, and pressure cells should get encoding that reads the stream rather than guessing at the bytes. DS-11, a production broker bridge, and a clean release stand between today and that fleet.

### Bento Cell 22

> 09.2 · WHAT WORKS NOW Working today: 6.83× mean compression across ten real sensor datasets, with 27 of 27 determinism tests passing.

### Bento Cell 23

> 09.3 · WHAT'S STILL OPEN Still open: DS-11 blocked, no production broker bridge, PyPI 0.1.1 stale, DS-12 competitor gap named.

### Bento Cell 24

> 09.4 · SENSOR HISTORY · NEAR-TERM (12–24 MO) Factories keep the whole stream A plant manager who used to downsample vibration and pressure traces for storage can now retain the full record. When a bearing fails, the engineer asking what this machine sounded like a month ago gets an actual answer, not a coarse summary.

### Bento Cell 25

> 09.5 · FLEET ECONOMICS · NEAR-TERM (12–24 MO) Bandwidth bills shrink with the fleet A connected-device team running thousands of cellular sensors pays for every byte over the radio. Reading the shape instead of the bytes turns a 2.87× compression budget into a 6.83× one, so the line item that funds the next product hardware refresh actually moves.

### Bento Cell 26

> 09.6 · CODEC ROUTING · MID-TERM (24–48 MO) Telemetry platforms pick by signal An IoT platform team can route smooth-trajectory streams through this codec and keep zstd for the regular byte patterns it handles best. DS-12 stays named in the routing table, so the choice is transparent to anyone procuring the platform.

### Bento Cell 27

> 09.7 · INDUSTRIAL ARCHIVE · MID-TERM (24–48 MO) Telemetry archives become searchable A reliability engineer comparing this year's compressor cycles to last year's stops grepping log files and starts asking the archive about shape directly. Pressure rises, route arcs, voltage steps and vibration drift turn into records other engineers can find.

### Bento Cell 28

> 09.8 · SHAPE-NATIVE EDGE · PARADIGM (48 MO+) The edge speaks in signals When devices ship signal shape rather than anonymous bytes, the connected-product industry stops treating telemetry as raw exhaust. Engineers, regulators, and customers can ask which device produced which behaviour and get a deterministic answer back, not a guess pulled from logs.

</details>

---

Source mapping: product route `/encoding/ZPE-IoT/` -> live public repo `Zer0pa/ZPE-IoT`. README generated from product-page authority plus retained install/dev commands only.
