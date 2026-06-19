# ZPE-IoT

## Package Install

Installable package: `python3.11 -m pip install zpe-iot`.
Current release: `0.1.1` on [PyPI](https://pypi.org/project/zpe-iot/).
Source: [Zer0pa/ZPE-IoT](https://github.com/Zer0pa/ZPE-IoT/).

```bash
python3.11 -m pip install zpe-iot
```

For full install, smoke, source, and developer commands, [click here](#install-developer-commands-detailed).

---

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><span><b>00 · ZPE-IoT</b> · TELEMETRY CODEC</span> <span>DEVELOPER-READY · STALE PYPI</span></div>
      <h1>Telemetry That <span>Keeps Its Shape</span></h1>
      <p><strong>Live experiment. Not a release. Ambition headlined. Claims bounded.</strong></p>
      <p>A codec that reads the shape of sensor streams · <em>zpe-iot</em> 0.1.1 · PyPI · github.com/Zer0pa/ZPE-IoT</p>
      <p>An accelerometer on a robot arm traces a smooth curve. A GPS tag follows a path. A pressure sensor rises and falls on a schedule. General compressors don't see any of that &mdash; they treat sensor data as bytes. ZPE-IoT reads the shape underneath: 6.83&times; mean compression across ten real sensor datasets, ten wins out of ten against zstd's 2.87&times;. DS-12 stays on the page too &mdash; zstd 5957&times; to our 120&times; &mdash; disclosed and named.</p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<figure>
        <div><img src="docs/assets/product-page-mechanics.gif" alt="ZPE-IoT approved scientific square mechanics diagram showing bounded-lossy sensor delta codec mechanics."></div>
        <figcaption><b>Scope:</b> real sensor datasets DS-01..DS-10. DS-12 comparator loss stays visible; this is a codec, not an IoT platform.</figcaption>
      </figure>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>01 · THE GAP</b> <span>BYTES, NOT SIGNALS</span></div>
      <h2>Sensor streams carry a shape. General-purpose codecs see only bytes &mdash; they don't read it.</h2>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>02 · MARKETS</b> <span>ADJACENT FORECASTS</span></div>
      <div>
        <div>
          <div><span>IoT analytics</span>  <span>'30 · $84.2B</span></div>
          <div><span>Sensor market</span>  <span>'30 · $426.2B</span></div>
          <div><span>Industrial IoT</span>  <span>'30 · $110.6B</span></div>
          <div><span>Edge telemetry software</span>  <span>'30 · $18.4B</span></div>
          <div><span>Connected devices</span>  <span>'31 · $1,567.0B</span></div>
        </div>
      </div>
      <div>Adjacent forecasts; ZPE-IoT is the encoding layer beneath sensor scale, not an IoT platform claim.</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="50%" valign="top">
<div><b>03 · VALUE OF MARKET</b></div>
      <div>$426.2<span>B</span></div>
      <div>The 2030 sensor market; deterministic telemetry encoding is a quieter infrastructure layer beneath it.</div>
</td>
<td width="50%" valign="top">
<div><b>04 · INSIGHT</b></div>
      <h2>Sensor data has a shape. <span>A codec can read it.</span></h2>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="50%" valign="top">
<div><b>05.1 · CURRENT TECH</b> <span>BYTES, NOT SIGNALS</span></div>
        <p>Sensor telemetry moves through MQTT, Kafka, or SparkplugB and gets squeezed by zstd or gzip on the way. Lossless baselines see bytes &mdash; not the smooth curve of an accelerometer, the arc of a GPS path, or the rhythm of pressure.</p>
</td>
<td width="50%" valign="top">
<div><b>05.2 · OUR TECH</b> <span>READ THE SHAPE</span></div>
        <p>ZPE-IoT reads the signal type &mdash; accelerometer, GPS, pressure, voltage &mdash; and encodes around its shape. The codec is bounded-lossy: it keeps what matters in a smooth trajectory and discards the rest. <strong>6.83&times;</strong> mean compression across ten real sensor datasets. Ten wins out of ten against zstd's <strong>2.87&times;</strong> baseline.</p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>05.3 · BENCHMARKS</b> <span>REAL SENSOR DATA</span></div>
      <div>
        <div>
          <div><span>E1 wins</span><b>10 / 10</b><small>DS-01..DS-10</small></div>
          <div><span>Mean CR</span><b>6.83&times;</b><small>vs zstd 2.87&times;</small></div>
          <div><span>Strict DT</span><b>27 / 27</b><small>tests, not bridge proof</small></div>
          <div><span>DS-12</span><b>disclosed</b><small>competitor win</small></div>
        </div>
        <div>
          <div><span>DS-04 ZPE</span>  <span>7.16&times;</span></div>
          <div><span>DS-07 ZPE</span>  <span>6.98&times;</span></div>
          <div><span>DS-12 zstd</span>  <span>5957&times;</span></div>
        </div>
      </div>
      <div><b>Bars:</b> ZPE wins DS-04 and DS-07; DS-12 competitor win disclosed beside them.</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="34%" valign="top">
<div><b>06 · MEASUREMENT</b> <span>WIN SURFACE + DS-12</span></div>
      <h2>Ten datasets carry the wins. <span>DS-12 sits beside them.</span></h2>
</td>
<td width="66%" valign="top">
<div><b>06.1 · COMPARATIVE PERFORMANCE · SENSOR TELEMETRY</b></div>
      <div>
        <div>
          <div><span>ZPE-IoT mean</span>  <span>6.83&times;</span></div>
          <div><span>zstd mean</span>  <span>2.87&times;</span></div>
          <div><span>ZPE-IoT &middot; DS-12</span>  <span>120.47&times;</span></div>
          <div><span>zstd &middot; DS-12</span>  <span>5957.82&times;</span></div>
        </div>
      </div>
      <div>Bounded-lossy <em>ZPE-IoT</em> against lossless baselines on accelerometer, GPS, pressure, and voltage telemetry &mdash; DS-01..DS-10. DS-12 competitor win disclosed alongside on an independent scale. DT-01..DT-27 determinism verified. Source: <em>proofs/benchmark/</em>.</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>07 · KEY METRICS</b> <span>MEASURED RESULTS</span></div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>07.1 · E1 WINS</b></div>
      <div>10 / 10</div>
      <div>DS-01..DS-10 · <b>ten real sensor datasets</b></div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>07.2 · MEAN CR</b></div>
      <div>6.83<span>&times;</span></div>
      <div>vs zstd <b>2.87&times;</b> · DS-01..DS-10 mean</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>07.3 · STRICT DT</b></div>
      <div>27 / 27</div>
      <div>DT-01..DT-27 · <strong>27 strict tests pass</strong></div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>07.4 · DS-12 BOUNDARY</b></div>
      <div>disclosed</div>
      <div>zstd <b>5957&times;</b> · ZPE 120&times; · competitor win</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>07.5 · RELEASE</b></div>
      <div>v0.1.1</div>
      <div>PyPI <b>0.1.1</b> · stale pending release</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>08 · DETERMINISM</b> <span>WHAT THE CODEC COMMITS</span></div>
      <h2>The codec commits what it can read. <span>DS-12 proves the limit.</span></h2>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="66%" valign="top">
<div><b>08.1 · WHAT DETERMINISTIC MEANS</b> <span>CODEC SURFACE ONLY</span></div>
      <p>ZPE-IoT commits deterministic encode/decode tests for the codec surface &mdash; not broker transport or downstream IoT-stack behaviour. DT-03 verifies 10,000-seed determinism, DT-11 verifies cross-platform parity, and DT-09 holds 0.031&nbsp;ms native encode latency.</p>
      <p>DS-12 is a different question. On that dataset a competitor codec reads the shape better: zstd reaches 5957&times; and ZPE-IoT reaches 120&times;. The win surface stays DS-01..DS-10, with DS-12 disclosed outside it on every page that reports the numbers.</p>
</td>
<td width="34%" valign="top">
<div><b>08.2 · HONEST BLOCKER</b></div>
      <span>Honest Blocker &middot;</span>
      <p><strong>DS-12 is a transparent competitor win &mdash; zstd 5957.82&times; against ZPE-IoT 120.47&times;.</strong> DS-11 is blocked. PyPI 0.1.1 sits stale pending the next release. No production MQTT, Kafka, or SparkplugB bridge is claimed yet &mdash; only the codec itself ships.</p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="33%" valign="top">
<div><b>09</b> </div>
      <h2>WHEN TELEMETRY KEEPS ITS <span>SHAPE.</span></h2>
</td>
<td width="67%" valign="top">
<div><b>09.1 · THE AMBITION</b></div>
      <p>The ambition is sensor transport that understands what it carries. An engineer running a fleet of accelerometers, GPS tags, and pressure cells should get encoding that reads the stream rather than guessing at the bytes. DS-11, a production broker bridge, and a clean release stand between today and that fleet.</p>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="33%" valign="top">
<div><b>09.2 · WHAT WORKS NOW</b></div>
        <h2>Working today: 6.83&times; mean compression across ten real sensor datasets, with 27 of 27 determinism tests passing.</h2>
</td>
<td width="67%" valign="top">
<div><b>09.3 · WHAT'S STILL OPEN</b></div>
        <h2>Still open: DS-11 blocked, no production broker bridge, PyPI 0.1.1 stale, DS-12 competitor gap named.</h2>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>09.4</b> &middot; SENSOR HISTORY · NEAR-TERM (12–24 MO)</div>
      <div>Factories keep the whole stream</div><div>A plant manager who used to downsample vibration and pressure traces for storage can now retain the full record. When a bearing fails, the engineer asking what this machine sounded like a month ago gets an actual answer, not a coarse summary.</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>09.5</b> &middot; FLEET ECONOMICS · NEAR-TERM (12–24 MO)</div>
      <div>Bandwidth bills shrink with the fleet</div><div>A connected-device team running thousands of cellular sensors pays for every byte over the radio. Reading the shape instead of the bytes turns a 2.87&times; compression budget into a 6.83&times; one, so the line item that funds the next product hardware refresh actually moves.</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>09.6</b> &middot; CODEC ROUTING · MID-TERM (24–48 MO)</div>
      <div>Telemetry platforms pick by signal</div><div>An IoT platform team can route smooth-trajectory streams through this codec and keep zstd for the regular byte patterns it handles best. DS-12 stays named in the routing table, so the choice is transparent to anyone procuring the platform.</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>09.7</b> &middot; INDUSTRIAL ARCHIVE · MID-TERM (24–48 MO)</div>
      <div>Telemetry archives become searchable</div><div>A reliability engineer comparing this year's compressor cycles to last year's stops grepping log files and starts asking the archive about shape directly. Pressure rises, route arcs, voltage steps and vibration drift turn into records other engineers can find.</div>
</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="100%" valign="top">
<div><b>09.8</b> &middot; SHAPE-NATIVE EDGE · PARADIGM (48 MO+)</div>
      <div>The edge speaks in signals</div><div>When devices ship signal shape rather than anonymous bytes, the connected-product industry stops treating telemetry as raw exhaust. Engineers, regulators, and customers can ask which device produced which behaviour and get a deterministic answer back, not a guess pulled from logs.</div>
</td>
</tr>
</table>

---

<a id="install-developer-commands-detailed"></a>

## Install / Developer Commands Detailed

<!-- INSTALL-DX:START -->
#### Package Install

Installable package: `python3.11 -m pip install zpe-iot`.
Current release: `0.1.1` on [PyPI](https://pypi.org/project/zpe-iot/).
Source: [Zer0pa/ZPE-IoT](https://github.com/Zer0pa/ZPE-IoT/).

```bash
python3.11 -m pip install zpe-iot
```

Import smoke:

```bash
python3.11 - <<'PY'
import importlib.metadata as md
import zpe_iot

print("zpe-iot", md.version("zpe-iot"))
PY
```


CLI smoke:

```bash
zpe-iot --help
```

Install success only proves package acquisition/import. Product scope, stale PyPI state, platform limits, and blockers remain in the front-door sections below.
- Version skew exists: root manifest is 0.1.1 while the Python package manifest still carries 0.1.0; align before publishing again.
<!-- INSTALL-DX:END -->

#### Quick Start

**Install from source:**

```bash
git clone https://github.com/Zer0pa/ZPE-IoT zpe-iot
cd zpe-iot
python -m pip install -e './python[dev]'
cargo test --manifest-path core/Cargo.toml --release
python -m pytest python/tests -v
```

**Run the benchmark receipt sanity check:**

```bash
python validation/benchmarks/export_public_benchmarks.py
```

---
