# Changelog

All notable changes to `fastcgi_wire` (`Blood-Libs/fastcgi-wire`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Strict FastCGI 1.0 §3.3 8-byte Big-Endian `RecordHeader` parser and encoder covering
  `FCGI_VERSION_1 = 1`, all 11 record types (`FCGI_BEGIN_REQUEST`..`FCGI_UNKNOWN_TYPE`),
  `Role` (`Responder`, `Authorizer`, `Filter`), `ProtocolStatus` (`RequestComplete`,
  `CantMpxConn`, `Overloaded`, `UnknownRole`), `FCGI_KEEP_CONN`, `0..255` byte padding, and
  `padding_for_align8`.
- Fixed 8-byte structured discrete bodies (`BeginRequestBody`, `EndRequestBody`,
  `UnknownTypeBody`) and complete FastCGI 1.0 §3.4 variable-length Name-Value pair codec
  (`1B < 128`, `4B >= 128` masked `0x7FFF_FFFF`, strict truncation and 31-bit overflow guards).
- Zero-allocation `@derive(Copy)` views and streaming iterators (`RecordView`, `RecordIter`,
  `ParamView`, `ParamIter`), proven under `@budget(max_heap_allocs: 0)`.
- Multiplexed connection reassembler (`RequestAccumulator`, `FastCgiSession`, `FeedEvent`)
  handling arbitrarily fragmented `PARAMS` (including single Name-Value pairs split across
  consecutive record boundaries), `STDIN`, `DATA`, `STDOUT`, `STDERR`, `AbortRequest`,
  `EndRequest`, DoS bounds (`max_active_requests`, `max_stream_bytes`), `ManagementCapabilities`
  (`FCGI_GET_VALUES` / `FCGI_GET_VALUES_RESULT`), and 1..=65535 `RequestIdAllocator`.
- Canonical zero-allocation `SliceFastCgiWriter` (proven under `@budget(max_heap_allocs: 0)`) and
  growable `FastCgiWriter` (`std.bytes.Bytes`) with automatic `> 65,535`-byte stream chunking,
  optional 8-byte alignment zero padding, and `begin_record` / `write_param` / `end_record`
  backpatching.
- 45 test suites (including upstream `cegla-fcgi 0.2.3` byte-vector parity, boundary `127`/`128`
  and `0x7FFF_FFFF` Name-Value tests, `> 65,535`-byte multi-chunk framing, cross-boundary `PARAMS`
  reassembly, `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and zero-trap
  fuzzing) passing `blood check`, `blood test --engine vm`, and `blood lint` with `0 lint findings`.
