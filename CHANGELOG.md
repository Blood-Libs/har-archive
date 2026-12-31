# Changelog

All notable changes to `har_archive` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-31

### Added

- Complete W3C HTTP Archive (HAR v1.2 and draft v1.3) domain model in pure Blood (`caps: []`, `0 unsafe`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible): `HarVersion`, `Har`, `Log`, `Creator`, `Page`, `PageTimings`, `Entry`, `Request`, `Response`, `Header`, `QueryString`, `Cookie`, `PostData`, `PostParam`, `Content`, `Cache`, `CacheState`, and `Timings`.
- Direct single-pass SIMD (`std.bytes.find_byte2`) + SWAR RFC 8259 streaming JSON parser (`parse_bytes`, `parse_bytes_with_limits`, `parse_str`, `parse_str_with_limits`) with zero intermediate `JsonValue` DOM tree, full Unicode `\uXXXX`/surrogate-pair decoding, key-order independence, unknown DevTools extension skipping, and anti-DoS `HarLimits`.
- Zero-allocation streaming scanner and canonical 64-bit FNV-1a fold (`scan_har_summary`, `scan_har_summary_with_limits`, `fold_har_stream`, `fold_har_stream_with_limits`, `digest_har`) proven `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- Waterfall performance analyzer and semantic HAR validator (`analyze_waterfall`, `slowest_entries`, `validate_har`, `extract_url_host`, `is_valid_iso8601_timestamp`) with latency percentiles (`min`/`p50`/`p90`/`p95`/`p99`/`max`/`mean`), status breakdown, timing phase totals, and HashDoS-safe per-domain aggregation via `std.SecureMap`.
- Canonical lossless JSON serializer (`HarWriter`, `to_json`, `to_json_pretty`, `to_json_pretty_with`, `write_json_into`).
- 37 unit, integration, round-trip, zero-allocation budget proof, `std.Tape` property, and adversarial zero-trap fuzz tests.
