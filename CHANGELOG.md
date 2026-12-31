# Changelog

All notable changes to `dicom_wire` are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core types (`types.blood`, `error.blood`):**
  - `@derive(Copy, Eq, Show)` zero-allocation `DicomError` taxonomy.
  - `Tag` with `(GGGG,EEEE)` formatter, flexible parser (`(GGGG,EEEE)`, `GGGG,EEEE`, `GGGGEEEE`), and Private / Private Creator / File Meta / Delimiter / Group Length predicates.
  - All 34 official NEMA PS3.5 Value Representations (`Vr`) with O(1) byte decoding, exact 13-long vs 21-short Explicit VR classification, official `0x00` vs `0x20` even-length padding rules, multi-string classification, and endian word sizes.
  - `TransferSyntax` UID resolution for Implicit VR LE, Explicit VR LE, Explicit VR BE, Deflated, and compressed/encapsulated Transfer Syntaxes (JPEG, JPEG-LS, JPEG 2000, HTJ2K, RLE).
- **Standard tag dictionary (`dict.blood`):**
  - Zero-allocation static PS3.6 dictionary covering File Meta (`0002`), Study/Series/SOP (`0008`, `0020`), Patient (`0010`), Acquisition (`0018`), Image/Pixel (`0028`, `7FE0`), Procedure/RWV (`0040`), Selector (`0072`), and Overlay (`60xx,3000`) tags.
- **Zero-copy streaming scanner (`reader.blood`):**
  - `@derive(Copy)` `DicomReader` over `[u8]` using `std.bytes.load_u{16,32,64}_{le,be}`, supporting preamble + `"DICM"` validation, Explicit LE/BE and Implicit LE element headers, sequence item/delimiter headers, and zero-allocation nested `skip_element` (`@budget(max_heap_allocs: 0)` verified).
- **Dataset model & full parser (`dataset.blood`, `parser.blood`):**
  - `parse_dicom_file` and `parse_dataset` with File Meta `0002` group length + end-of-group fallback, nested `SQ` sequences (defined & undefined lengths), encapsulated Pixel Data `(7FE0,0010)` BOT + fragments, `MAX_DEPTH = 64` recursion guard, element count cap, and typed accessors (`get_str`, `get_multi_str`, `get_u16`/`i16`/`u32`/`i32`/`f32`/`f64`, `get_is_i64`, `get_ds_f64`, `get_sequence`, `get_bytes`, plus multi-value array and `AT`/`u64`/`i64` accessors).
- **Single-pass writer (`writer.blood`):**
  - `write_dicom_file`, `write_dicom_file_with_ts`, `write_dataset`, and `write_dataset_into` with exact `(0002,0000)` `FileMetaInformationGroupLength`, automatic VR padding, canonical ascending tag sorting, defined/undefined `SQ` encoding, encapsulated Pixel Data writing, and automatic LE <-> BE word byte-swapping.
- **PHI anonymizer (`anonymize.blood`):**
  - `anonymize_dataset`, `anonymize_dataset_with`, `anonymize_file`, and `anonymize_file_with` clearing/replacing standard PHI attributes recursively through nested `SQ` sequences with optional Private Tag removal.
- **Verification suite (`core_tests.blood`, `parser_writer_tests.blood`, `property_tests.blood`):**
  - Comprehensive unit, upstream-vector, round-trip, transcoding, `@budget(max_heap_allocs: 0)`, error-path, and `std.Tape` fuzzing/property tests.
