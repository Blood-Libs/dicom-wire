# dicom-wire (`dicom_wire` v0.1.0)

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

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream `Enet4/dicom-rs` (`v0.10.1`, MIT OR Apache-2.0) and NEMA DICOM PS3.5 / PS3.6 / PS3.10 / PS3.15 attribution.
