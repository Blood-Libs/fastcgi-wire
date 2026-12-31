# NOTICE

`fastcgi_wire` (`Blood-Libs/fastcgi-wire`) is an independent, clean-room pure Blood
implementation of the **FastCGI 1.0 Specification** binary wire protocol codec (8-byte Big-Endian
record header, all 11 record types `FCGI_BEGIN_REQUEST`..`FCGI_UNKNOWN_TYPE`, roles
`Responder`/`Authorizer`/`Filter`, `FCGI_KEEP_CONN`, `BeginRequestBody`, `EndRequestBody`,
`UnknownTypeBody`, variable-length Name-Value pair codec `1B < 128` / `4B >= 128` masked
`0x7FFF_FFFF`, zero-allocation `RecordView` / `RecordIter` / `ParamView` / `ParamIter` proven
under `@budget(max_heap_allocs: 0)`, multiplexed `RequestAccumulator` / `FastCgiSession`,
1..=65535 `RequestIdAllocator`, `ManagementCapabilities` for `FCGI_GET_VALUES`, and zero-alloc
`SliceFastCgiWriter` + growable `FastCgiWriter` with automatic `> 65,535`-byte fragmentation and
8-byte alignment padding).

## Upstream Reference Studied

- **Project:** `ferronweb/cegla` (crate `cegla-fcgi` `0.2.3`)
  - **Repository:** <https://github.com/ferronweb/cegla>
  - **Crates.io `cegla-fcgi 0.2.3` VCS SHA (`.cargo_vcs_info.json`):** `fb80f2f0d78aa8a2dadae174e916a10870deda83`
  - **Upstream Git `HEAD` inspected:** `f38e3569a82a86e445faa569c6253aed6a621516` (`cegla-fcgi/src/` byte-identical to `0.2.3`)
  - **Original Authors / Copyright:** Copyright (c) 2025-2026 Ferron; Dorian Niemiec (`dorian@ferron.sh`)
  - **Original License:** `MIT`

## Specification Implemented

- **FastCGI 1.0 Specification** (Mark R. Brown, Open Market, Inc., April 29, 1996):
  - §3.3 Records (8-byte Big-Endian header: `version = 1`, `type`, 16-bit `requestId`, 16-bit
    `contentLength`, 8-bit `paddingLength`, `reserved`; recommended 8-byte alignment padding;
    empty stream terminator records).
  - §3.4 Name-Value Pairs (1-byte length `0..=127` when MSB == 0; 4-byte Big-Endian length
    `0..=0x7FFF_FFFF` when MSB == 1, masked `0x7FFF_FFFF`).
  - §4.1 `FCGI_GET_VALUES` & `FCGI_GET_VALUES_RESULT` (`requestId == 0`, `FCGI_MAX_CONNS`,
    `FCGI_MAX_REQS`, `FCGI_MPXS_CONNS`, omitting unrecognized variable names).
  - §4.2 `FCGI_UNKNOWN_TYPE` (8-byte `FCGI_UnknownTypeBody`, `requestId == 0`).
  - §5.1 `FCGI_BEGIN_REQUEST` (8-byte `FCGI_BeginRequestBody`: `role`, `FCGI_KEEP_CONN` flag).
  - §5.2 `FCGI_PARAMS` (variable-length Name-Value byte stream, reassembled across record
    boundaries).
  - §5.3 `FCGI_STDIN`, `FCGI_STDOUT`, `FCGI_STDERR`, `FCGI_DATA` byte streams.
  - §5.4 `FCGI_ABORT_REQUEST` (empty discrete record).
  - §5.5 `FCGI_END_REQUEST` (8-byte `FCGI_EndRequestBody`: 32-bit BE `appStatus`,
    `protocolStatus` `0..=3`).
  - §6 Roles (`FCGI_RESPONDER = 1`, `FCGI_AUTHORIZER = 2`, `FCGI_FILTER = 3`).

## Upstream Compatibility Notes (`cegla-fcgi 0.2.3`)

- `cegla-fcgi 0.2.3`'s `Record::decode` and `NameValuePair::decode` allocate owned `Vec<u8>`
  buffers per record and per Name-Value pair and return `Ok(None)` when fewer than 8 header bytes
  remain. `fastcgi_wire` exposes zero-allocation `@derive(Copy)` streaming iterators
  (`RecordIter`, `ParamIter`) and `SliceFastCgiWriter` proven under `@budget(max_heap_allocs: 0)`
  while strictly distinguishing exact EOF from truncated headers, bodies, padding, or Name-Value
  pairs and enforcing `request_id` management/application invariants.
- Both `fastcgi_wire` (`caps: []`, `0 unsafe`, zero external dependencies) and `cegla-fcgi 0.2.3`
  (`default-features = false`) target both Linux x86_64 native and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
