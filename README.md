# `har_archive` — Pure Blood W3C HTTP Archive (`.har` v1.2 / v1.3) Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/har-archive/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/har-archive/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/har-archive@v0.1.0 --name har_archive`
> **Docs & Benchmarks:** [blood-libs.github.io/har-archive/](https://blood-libs.github.io/har-archive/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.443 ms | 1.840 ms | **Blood 4.15× faster** |
| WASM32 `Oz` gz | 36.7 KiB | 63.1 KiB | -42% |
| Native ELF / RSS | 245.3 KiB / 1932 KiB | 610.3 KiB / 9460 KiB | -60% ELF |
| LLVM Tests | 37/37 passed (0.91s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-dependency **W3C HTTP Archive (`.har` v1.2 & draft v1.3)** toolkit in
pure **Blood `v0.0.26`** with behavioral parity against
[`mandrean/har-rs`](https://github.com/mandrean/har-rs) (`har 0.9.0`), featuring direct
single-pass SIMD/SWAR streaming JSON parsing (zero intermediate `JsonValue` DOM),
`@budget(max_heap_allocs: 0)` traffic scanning & FNV-1a streaming digest, waterfall
latency/domain analytics, semantic HAR validation, and canonical lossless JSON writing.

## Capabilities & Scope

- **Direct Single-Pass Streaming JSON Parser (`json_cursor.blood`, `parser.blood`):**
  - SIMD byte scanning (`std.bytes.find_byte2`) + 8-byte SWAR control-character checking
    parsing directly from UTF-8 `[u8]` into typed HAR models without constructing any
    intermediate `JsonValue` DOM tree.
  - Full RFC 8259 compliance: UTF-8 validation, `\uXXXX` + UTF-16 surrogate pairs, escaped
    object keys, arbitrary key order across all nested objects, strict finite IEEE-754
    `f64` and exact `i64` bounds, and strict validation + skipping of browser DevTools
    extensions (`_priority`, `_initiator`, `_resourceType`, `_fromCache`).
  - Anti-DoS `HarLimits` (`max_depth`, `max_entries`, `max_pages`, `max_array_items`,
    `max_string_bytes`).
- **Complete W3C HAR v1.2 & Draft v1.3 Model (`types.blood`, `error.blood`):**
  - `HarVersion` (`V1_2`, `V1_3`), `Har`, `Log`, `Creator` (`creator` / `browser`),
    `Page`, `PageTimings`, `Entry`, `Request`, `Response`, `Header`, `QueryString`,
    `Cookie`, `PostData`, `PostParam`, `Content`, `Cache`, `CacheState`, and `Timings`.
  - Exact parity with `har 0.9.0` default rules: omitted/null `headersSize`, `bodySize`,
    `content.size` decode to `-1`; omitted optional timings (`blocked`, `dns`, `connect`,
    `ssl`, `onContentLoad`, `onLoad`) decode to `Some(-1.0)` while explicit JSON `null`
    decodes to `None`.
- **Zero-Allocation Streaming Scanner (`stream.blood`):**
  - `scan_har_summary` / `scan_har_summary_with_limits` and `fold_har_stream` /
    `fold_har_stream_with_limits` proven `@budget(max_heap_allocs: 0)` in the Blood BIR
    VM — traverses the full `.har` archive with zero heap allocations, accumulating
    counts, status classes, byte totals, latency stats, and a canonical
    key-order-independent 64-bit FNV-1a digest matching `digest_har(parse_bytes(raw)?)`
    bit-for-bit.
- **Waterfall Performance Analyzer & Validator (`analyze.blood`):**
  - `analyze_waterfall`: computes status breakdown (`1xx`–`5xx`/other), transfer & content
    bytes, compression savings, cache hits, phase timing totals (`blocked`, `dns`,
    `connect`, `ssl`, `send`, `wait`, `receive`), latency percentiles (`min`, `p50`,
    `p90`, `p95`, `p99`, `max`, `mean`), and HashDoS-safe per-domain traffic & error
    statistics (`std.SecureMap`).
  - `slowest_entries`: returns top-N slowest entry indices in descending latency order.
  - `validate_har`: verifies creator metadata, unique `page.id`, ISO 8601 timestamps,
    `entry.pageref` referential integrity, HTTP status range, and timing consistency
    (including W3C HAR 1.2 `ssl <= connect` checks).
- **Canonical JSON Writer (`writer.blood`):**
  - `HarWriter`, `to_json`, `to_json_pretty`, `to_json_pretty_with`, and `write_json_into`
    with complete RFC 8259 control-character escaping, shortest round-trip IEEE-754 float
    serialization, and 100% lossless round-trip through `parse_bytes`.

## Installation

Add `har_archive` to your `package.blood`:

```blood
Package {
    name: "my_har_tool"
    src: "."
    deps: [
        Dep {
            name: "har_archive"
            git: "https://github.com/Blood-Libs/har-archive"
            tag: "v0.1.0"
            caps: []
        }
    ]
    caps: []
}
```

## Quick Start

### Parse, Validate & Analyze Waterfall

```blood
let raw: str = """
{
  "log": {
    "version": "1.2",
    "creator": { "name": "ExampleCapture", "version": "1.0" },
    "pages": [
      {
        "startedDateTime": "2026-04-16T12:00:00Z",
        "id": "page_0",
        "title": "Home",
        "pageTimings": { "onContentLoad": 320.0, "onLoad": 680.5 }
      }
    ],
    "entries": [
      {
        "pageref": "page_0",
        "startedDateTime": "2026-04-16T12:00:00.100Z",
        "time": 42.5,
        "request": {
          "method": "GET",
          "url": "https://api.example.test/v1/feed",
          "httpVersion": "HTTP/2.0",
          "cookies": [],
          "headers": [{ "name": "Accept", "value": "application/json" }],
          "queryString": [],
          "headersSize": 96,
          "bodySize": 0
        },
        "response": {
          "status": 200,
          "statusText": "OK",
          "httpVersion": "HTTP/2.0",
          "cookies": [],
          "headers": [{ "name": "Content-Type", "value": "application/json" }],
          "content": { "size": 1024, "mimeType": "application/json" },
          "headersSize": 120,
          "bodySize": 512
        },
        "cache": {},
        "timings": { "blocked": 1.0, "dns": 2.5, "connect": 8.0, "ssl": 5.0, "send": 0.5, "wait": 25.5, "receive": 5.0 }
      }
    ]
  }
}
"""

let har: har_archive.Har = har_archive.parse_str(raw)?
assert har_archive.validate_har(har).passed()

let report: har_archive.WaterfallReport = har_archive.analyze_waterfall(har)
let _ = (report.total_requests, report.latency.p95_ms, report.domains.len())
```

### Zero-Allocation Streaming Summary & Digest (`@budget(max_heap_allocs: 0)`)

```blood
let bytes: [u8] = raw
let summary: har_archive.HarSummary = har_archive.scan_har_summary(bytes)?
let digest: u64 = har_archive.fold_har_stream(bytes)?
assert summary.digest == digest
assert digest == har_archive.digest_har(har)
```

### Canonical Lossless JSON Serialization

```blood
let compact: str = har_archive.to_json(har)
let pretty: str = har_archive.to_json_pretty(har)
assert har_archive.parse_str(compact)? == har
assert har_archive.parse_str(pretty)? == har
```

## Coverage & Parity Matrix vs `har 0.9.0`

| Area | Feature | Status | Notes |
|---|---|---|---|
| Spec versions | HAR v1.2 (`"1.2"`) and draft v1.3 (`"1.3"`) | Complete | Single-pass version dispatch without intermediate `JsonValue` DOM |
| Root & metadata | `log`, `version`, `creator`, `browser`, `pages`, `entries`, `comment` | Complete | Enforces `MissingLog`, `MissingVersion`, `UnsupportedVersion` |
| Pages & timings | `Page`, `PageTimings` (`onContentLoad`, `onLoad`, `comment`) | Complete | Preserves omitted (`Some(-1.0)`) vs explicit `null` (`None`) |
| Requests | `method`, `url`, `httpVersion`, `cookies`, `headers`, `queryString`, `postData`, `headersSize`, `bodySize`, `headersCompression`, `comment` | Complete | Case-insensitive `Request.header_value` helper |
| PostData | `mimeType`, `text`, `params` (`name`, `value`, `fileName`, `contentType`, `encoding`, `comment`), `encoding`, `comment` | Complete | Supports both raw text and multipart/form params |
| Responses | `status`, `statusText`, `httpVersion`, `cookies`, `headers`, `content`, `redirectURL`, `headersSize`, `bodySize`, `headersCompression`, `comment` | Complete | Case-insensitive `Response.header_value` helper |
| Content & Cache | `Content` (`size`, `compression`, `mimeType`, `text`, `encoding`, `comment`), `Cache` (`beforeRequest`, `afterRequest`, `comment`), `CacheState` | Complete | Lossless base64/text preservation |
| Timings | `blocked`, `dns`, `connect`, `send`, `wait`, `receive`, `ssl`, `comment` | Complete | Exact `f64` parsing + `Timings.total_active_ms()` avoiding SSL double-count |
| Streaming scanner | `scan_har_summary`, `fold_har_stream`, `digest_har` | Blood-only bonus | Proven `@budget(max_heap_allocs: 0)` in BIR VM; key-order independent |
| Analytics & validation | `analyze_waterfall`, `slowest_entries`, `validate_har`, `extract_url_host` | Blood-only bonus | Latency percentiles, HashDoS-safe domain totals (`std.SecureMap`), ISO 8601 & `pageref` checks |
| Writer | `HarWriter`, `to_json`, `to_json_pretty`, `to_json_pretty_with`, `write_json_into` | Complete | Full RFC 8259 escaping & 100% lossless round-trip |
| YAML export | Optional `yaml` feature (`har::to_yaml`) | Out of scope | Pure JSON codec with zero external dependencies (`caps: []`) |

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `har` 0.9.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`13244744473645602939`), ABBA interleaving, and `5×` liveness gates. Full harness and all 237 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 233-har-archive Benchmark Workload (W3C HAR v1.2 JSON Parsing & Full Archive Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.443 ms/call | 1.840 ms/call | **Blood 4.15× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1932 KiB | 9460 KiB | -80% |
| **Native ELF binary** (stripped release) | 245.3 KiB | 610.3 KiB | -60% |
| **Release build time** (cold) | 2.8s | 13.1s | 4.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.587 ms/call | 2.074 ms/call | **Blood 3.53× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 133.1 KiB / **48.1 KiB** | 309.0 KiB / 96.0 KiB | -50% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 70.8 KiB / **36.7 KiB** | 177.7 KiB / 63.1 KiB | -42% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=37 executed=37 passed=37 failed=0 skipped=0 refused=0` (0.91s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.15× faster natively** (`0.443 ms` vs `1.840 ms`) and **Blood is 3.53× faster in WASM32** (-42% `Oz` gz), with `0 unsafe`, `caps: []`, -60% native ELF, and -80% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
