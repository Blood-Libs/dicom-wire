# dicom-wire (`dicom_wire` v0.1.0)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/dicom-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/dicom-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/dicom-wire@v0.1.0 --name dicom_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/dicom-wire/](https://blood-libs.github.io/dicom-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.104 ms | 0.296 ms | **Blood 2.85× faster** |
| WASM32 `Oz` gz | 17.8 KiB | 280.9 KiB | -94% |
| Native ELF / RSS | 186.8 KiB / 1888 KiB | 1084.2 KiB / 3500 KiB | -83% ELF |
| LLVM Tests | 18/18 passed (0.96s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) binary parser, serializer, zero-copy streaming scanner, standard tag dictionary, and PHI anonymizer for **NEMA DICOM PS3.5 / PS3.10** medical imaging files.

## Highlights

- **100% pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (Blood `std` only), zero disk or network I/O — operates purely over `[u8]` on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-copy streaming scanner:** `DicomReader` (`@derive(Copy)`) scans Explicit VR LE/BE and Implicit VR LE element headers, sequence item/delimiter headers, and skips nested `SQ` sequences and encapsulated Pixel Data in **0 heap allocations** (verified by `@budget(max_heap_allocs: 0)` tests).
- **Complete DICOM PS3.5 / PS3.10 wire support:**
  - 128-byte preamble + `"DICM"` magic validation (plus optional preamble-free mode).
  - File Meta Information Group `0002` (Explicit VR LE, exact `(0002,0000)` `FileMetaInformationGroupLength` + end-of-group fallback).
  - Transfer Syntaxes: **Explicit VR Little Endian** (`1.2.840.10008.1.2.1`), **Implicit VR Little Endian** (`1.2.840.10008.1.2`), **Explicit VR Big Endian** (`1.2.840.10008.1.2.2`), plus detection and encapsulated Pixel Data `(7FE0,0010)` parsing for compressed Transfer Syntaxes (JPEG Baseline/Extended/Lossless, JPEG-LS, JPEG 2000, HTJ2K, RLE).
  - All **34 official Value Representations (VRs)** with exact PS3.5 Table 7.1-1 short (21 VRs, 16-bit length) vs. long (13 VRs: `OB`, `OD`, `OF`, `OL`, `OV`, `OW`, `SQ`, `SV`, `UC`, `UN`, `UR`, `UT`, `UV`, 2 reserved bytes + 32-bit length) header framing and official even-length padding (`0x00` for `UI`/binary vs `0x20` for string VRs).
  - Nested `SQ` sequences with both defined and undefined (`0xFFFF_FFFF`) lengths and `(FFFE,E000)` / `(FFFE,E00D)` / `(FFFE,E0DD)` delimiters, hardened with `MAX_DEPTH = 64` and element-count caps.
  - Typed accessors (`get_str`, `get_multi_str`, `get_u16`, `get_i16`, `get_u32`, `get_i32`, `get_f32`, `get_f64`, `get_is_i64`, `get_ds_f64`, `get_sequence`, `get_bytes`, plus array and `AT`/`u64`/`i64` element accessors).
  - Single-pass serializer (`write_dicom_file`, `write_dicom_file_with_ts`, `write_dataset`) with automatic even padding, canonical ascending tag sorting, exact `(0002,0000)` length computation, and automatic LE <-> BE word byte-swapping when transcoding.
  - Recursive PHI anonymizer (`anonymize_dataset`, `anonymize_file`) preserving clinical geometry and Pixel Data.

## Installation

Add `dicom_wire` to your `package.blood` dependencies:

```blood
Dep {
    name: "dicom_wire"
    source: .Git { url: "https://github.com/Blood-Libs/dicom-wire.git", tag: "v0.1.0" }
    caps: []
}
```

## Quick Example

```blood
namespace app

pub fn inspect_and_anonymize(raw: [u8]) -> Vec<u8> fails { dicom_wire.DicomError } {
    let file: dicom_wire.DicomFile = dicom_wire.parse_dicom_file(raw)?
    let _patient = file.dataset.get_str(dicom_wire.TAG_PATIENT_NAME)?
    let _rows = file.dataset.get_u16(dicom_wire.TAG_ROWS)?
    let _cols = file.dataset.get_u16(dicom_wire.TAG_COLUMNS)?

    dicom_wire.anonymize_file(mut file)
    dicom_wire.write_dicom_file_with_ts(file, .ExplicitVrLittleEndian)?
}
```

## Coverage vs. Upstream (`Enet4/dicom-rs` v0.10.1)

| Area | `dicom_wire` v0.1.0 | `dicom-rs` v0.10.1 |
|---|---|---|
| PS3.10 Preamble + `"DICM"` + File Meta `0002` | Full (`0002,0000` + fallback) | Full (`FileMetaTable`) |
| Explicit VR LE / Implicit VR LE / Explicit VR BE | Full (read + write + transcode) | Full |
| All 34 official VRs (13 long + 21 short) | Full | Full |
| Nested `SQ` (defined & undefined lengths) | Full + `MAX_DEPTH = 64` guard | Full |
| Encapsulated Pixel Data `(7FE0,0010)` BOT + fragments | Full (read + write) | Full |
| Zero-copy streaming scanner (`@budget(max_heap_allocs: 0)`) | Full (`DicomReader`) | Streaming via `Read` + buffers |
| Standard Tag Dictionary | Essential clinical & meta subset (~120 tags, O(1) static) | Full PS3.6 (~5,000 tags) |
| PHI Anonymizer | Built-in (`anonymize_dataset` / `anonymize_file`) | External / manual `AttributeOp` |
| Deflated Transfer Syntax (`1.2.840.10008.1.2.1.99`) | Detected; rejected as `UnsupportedTransferSyntax` | Optional `deflate` feature |
| Compressed pixel codecs (JPEG / JPEG2000 / RLE) | Encapsulated framing only (no pixel decoding) | Separate `dicom-pixeldata` crate |
| Non-UTF-8 DICOM Specific Character Sets (ISO-2022, GB18030) | UTF-8 / ASCII text decoding | `encoding` crate codecs |
| DICOM Networking (DIMSE / UL) | Out of scope (pure wire lib) | Separate `dicom-ul` crate |

## Known Limitations

- **Deflated Transfer Syntax (`1.2.840.10008.1.2.1.99`):** Recognized by UID and rejected cleanly with `DicomError.UnsupportedTransferSyntax` (no inflate/deflate wrapper is bundled in `v0.1.0`).
- **Image decompression:** Compressed Transfer Syntaxes (JPEG, JPEG-LS, JPEG 2000, HTJ2K, RLE) are fully parsed at the wire/fragment level (`EncapsulatedPixelData`), without decoding pixel bitstreams into raw rasters.
- **Character sets:** String accessors decode UTF-8 / ASCII bytes directly (matching `ISO_IR 192` and default `ISO_IR 6` / ASCII subsets of `ISO_IR 100`); legacy multi-byte ISO-2022 escape switching is not implemented in `v0.1.0`.
- **Standard Dictionary size:** Covers essential File Meta, Patient, Study/Series/SOP, Acquisition, Image/Pixel, Procedure/RWV, Selector, and Overlay tags for Implicit VR resolution; tags outside this set default to `UN` (or `OW`/`UL`/`LO` per PS3.5 structural rules).

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `dicom-core` 0.10.1 + `dicom-object` 0.10.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`3456709418508918405`), ABBA interleaving, and `5×` liveness gates. Full harness and all 124 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 119-dicom-wire Benchmark Workload (NEMA DICOM PS3.5 / PS3.10 Binary Parsing Across Explicit LE, Implicit LE & Explicit BE)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.104 ms/call | 0.296 ms/call | **Blood 2.85× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1888 KiB | 3500 KiB | -46% |
| **Native ELF binary** (stripped release) | 186.8 KiB | 1084.2 KiB | -83% |
| **Release build time** (cold) | 1.8s | 13.3s | 7.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.152 ms/call | 0.410 ms/call | **Blood 2.71× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 63.2 KiB / **20.4 KiB** | 662.4 KiB / 279.6 KiB | -93% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 41.5 KiB / **17.8 KiB** | 612.6 KiB / 280.9 KiB | -94% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=18 executed=18 passed=18 failed=0 skipped=0 refused=0` (0.96s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.85× faster natively** (`0.104 ms` vs `0.296 ms`) and **Blood is 2.71× faster in WASM32** (-94% `Oz` gz), with `0 unsafe`, `caps: []`, -83% native ELF, and -46% Peak RSS.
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

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream `Enet4/dicom-rs` (`v0.10.1`, MIT OR Apache-2.0) and NEMA DICOM PS3.5 / PS3.6 / PS3.10 / PS3.15 attribution.
