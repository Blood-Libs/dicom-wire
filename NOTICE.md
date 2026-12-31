# Third-Party Notices & Specification Attribution

`dicom-wire` (`dicom_wire` v0.1.0) is an independent, clean-room pure Blood implementation of the
DICOM binary wire format, Part 5 Data Structures and Encoding, Part 6 Data Dictionary subset, and
Part 10 Media Storage and File Format.

## Upstream Reference Studied

- **Project:** [Enet4/dicom-rs](https://github.com/Enet4/dicom-rs)
- **Version / Commit studied:** `v0.10.1` (`1823b62dcbe9197475d0a54e53ccb6d2ce87c61c`)
- **Crates referenced:** `dicom-core`, `dicom-encoding`, `dicom-parser`, `dicom-object`,
  `dicom-dictionary-std`, `dicom-transfer-syntax-registry`
- **Original Authors / Copyright:** Eduardo Pinho and the DICOM-rs contributors
- **Original License:** Dual-licensed under MIT OR Apache-2.0
- **Notes:** No Rust source code from `dicom-rs` is compiled into or distributed with `dicom_wire`.
  `dicom-rs` was studied as a reference specification and interoperability baseline (including
  standard tag VR mappings and File Meta Information / Explicit / Implicit VR wire behavior).

## Standards Referenced

- **NEMA PS3.5** — DICOM Data Structures and Encoding (Transfer Syntaxes, Value Representations,
  Explicit vs. Implicit VR encoding, 16-bit vs. 32-bit Value Length fields, even-length padding,
  nested Sequences `SQ` with defined and undefined lengths, Sequence/Item Delimitation Items, and
  Encapsulated Pixel Data Basic Offset Table + fragments).
- **NEMA PS3.6** — DICOM Data Dictionary (standard tag numbers, VRs, and keywords).
- **NEMA PS3.10** — DICOM Media Storage and File Format for Media Interchange (128-byte preamble,
  `"DICM"` magic prefix, File Meta Information Group `0002` encoded in Explicit VR Little Endian).
- **NEMA PS3.15** — Security and System Management Profiles (Basic Application Level
  Confidentiality Profile PHI attribute de-identification).
