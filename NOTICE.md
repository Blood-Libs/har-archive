# NOTICE

`har_archive` (`Blood-Libs/har-archive`) is an independent, clean-room pure Blood
implementation of the W3C HTTP Archive (`.har` v1.2 and draft v1.3) codec, including a
direct single-pass streaming JSON parser, a zero-allocation summary & FNV-1a stream
scanner, a waterfall performance & latency-percentile analyzer, a semantic validator,
and a canonical lossless JSON writer.

## Upstream References Studied

- **Project:** `mandrean/har-rs` (crate `har` `0.9.0`)
  - **Repository:** <https://github.com/mandrean/har-rs>
  - **Published crate tarball studied:** `har-0.9.0.crate` (SHA-256 `b1a5d85b3350e0a55574c25163a0a3a06790aef27cdbd15637f425fe094f8d91`, VCS commit SHA `d57313e75c71a24d4fa28ae6cb70945a018c2b4a`)
  - **Upstream HEAD commit studied:** `7e6d6f6268a27fbe5986a4a5f84c53e1383dec57`
  - **Original Author:** Sebastian Mandrean (`Copyright (c) 2018-2020 Sebastian Mandrean`)
  - **Original License:** MIT License (`MIT`)
- **Specifications:**
  - W3C Web Performance Working Group — HTTP Archive (HAR) Format v1.2:
    <https://w3c.github.io/web-performance/specs/HAR/Overview.html>
  - HTTP Archive (HAR) Format v1.3 Draft:
    <https://github.com/ahmadnassri/har-spec/blob/master/versions/1.3.md>
  - IETF RFC 8259 — The JavaScript Object Notation (JSON) Data Interchange Format.

## Scope Implemented

- **Typed HAR v1.2 & v1.3 Domain Model (`types.blood`, `error.blood`):**
  - `HarVersion` (`V1_2`, `V1_3`), `Har`, `Log`, `Creator` (used for both `creator` and
    `browser`), `Page`, `PageTimings`, `Entry`, `Request`, `Response`, `Header`,
    `QueryString`, `Cookie`, `PostData`, `PostParam`, `Content`, `Cache`, `CacheState`,
    and `Timings` (including HAR v1.3 optional `headersCompression` and `encoding`).
  - Behavioral parity with `har 0.9.0` for omitted defaults (`-1` for unknown byte sizes,
    `Some(-1.0)` for omitted optional timings, `None` for explicit JSON `null`).
- **Direct Single-Pass Streaming JSON Parser (`json_cursor.blood`, `parser.blood`):**
  - SIMD-accelerated (`std.bytes.find_byte2`) and SWAR-accelerated control-byte validated
    RFC 8259 cursor parsing directly from `[u8]` into typed HAR structs with zero
    intermediate `JsonValue` DOM, full Unicode `\uXXXX`/UTF-16 surrogate pair decoding,
    key-order independence, unknown DevTools extension skipping, and anti-DoS `HarLimits`.
- **Zero-Allocation Streaming Scanner (`stream.blood`):**
  - `scan_har_summary` / `scan_har_summary_with_limits` and `fold_har_stream` /
    `fold_har_stream_with_limits`, proven `@budget(max_heap_allocs: 0)` in the Blood BIR
    VM, computing traffic counters and a canonical key-order-independent 64-bit FNV-1a
    digest matching `digest_har(parse_bytes(raw)?)` bit-for-bit.
- **Waterfall Analyzer & Validator (`analyze.blood`):**
  - `analyze_waterfall`, `slowest_entries`, `extract_url_host`, `is_valid_iso8601_timestamp`,
    and `validate_har`: status-class distribution (1xx–5xx), timing phase totals
    (blocked/DNS/connect/SSL/send/wait/receive), latency percentiles (`min`/`p50`/`p90`/
    `p95`/`p99`/`max`/`mean`), HashDoS-safe per-domain byte & error aggregation via
    `std.SecureMap`, and W3C HAR v1.2 semantic validation.
- **Canonical JSON Writer (`writer.blood`):**
  - `HarWriter`, `to_json`, `to_json_pretty`, `to_json_pretty_with`, and `write_json_into`
    with complete RFC 8259 escaping, shortest round-trip IEEE-754 formatting, and 100%
    lossless round-trip fidelity.

This repository contains no code copied verbatim from any upstream crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see `LICENSE`).
