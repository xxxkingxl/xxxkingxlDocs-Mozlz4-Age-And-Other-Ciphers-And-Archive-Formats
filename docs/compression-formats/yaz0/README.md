# Yaz0 / SZS

Initial reference for the `.yaz0` and `.szs` extensions.

## Overview

- **Compression type:** Nintendo LZ77 variant.
- **Known tools:** [FastYZ](https://github.com/aboood40091/FastYZ) and the TrueYZ implementation listed with that project.
- **Related formats:** Yaz0 data is commonly encountered with Nintendo content. The `.szs` extension is ambiguous and can also refer to other Nintendo file structures.

## Tools

- [FastYZ](https://github.com/aboood40091/FastYZ) — tool repository supplied for Yaz0 / SZS workflows.
- **TrueYZ** — listed as a byte-exact Yaz0 encoder implementation in the same project repository.

## To document

- Format structure and identification.
- FastYZ and TrueYZ build / usage instructions.
- Compression and decompression examples.
- What byte-exact encoding means in practice.
- Extension and container compatibility, especially the ambiguity of `.szs`.

## Notes

Do not assume every `.szs` file contains Yaz0-compressed data. Identify the actual structure before selecting a decoder.
