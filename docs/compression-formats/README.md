# Obscure Compression Formats

A growing reference for less-common, application-specific, and platform-specific compression formats. This section will document their formats, tools, command-line usage, compatibility, and practical workflows.

## Format index

| Format / extension | Compression type | Tool / implementation | Documentation |
|---|---|---|---|
| `.mozlz4` | LZ4 with Mozilla-specific framing | [mozlz4](https://github.com/andikleen/mozlz4) | [MozLZ4 guide](../mozlz4/README.md) |
| `.yaz0` / `.szs` | Nintendo LZ77 variant | [FastYZ](https://github.com/aboood40091/FastYZ) | [Yaz0 / SZS](yaz0/README.md) |
| `.yaz0` / `.szs` | Nintendo LZ77; byte-exact encoding | [TrueYZ](https://github.com/aboood40091/FastYZ) | [Yaz0 / SZS](yaz0/README.md) |
| `.mio0` | Nintendo 64 LZ77 variant | [MIO0](https://github.com/queueRAM/MIO0) | [MIO0](mio0/README.md) |
| `.prs` | Sega LZ77-style compression | [PRS](https://github.com/marco-calautti/PRS) | [PRS](prs/README.md) |
| `.aplib` | LZ77-based compression | [aPLib](https://github.com/ibsen/aplib) | [aPLib](aplib/README.md) |
| `.lz11` | Nintendo extended LZ77 | [AuroraLib.Compression](https://github.com/Venomalia/AuroraLib.Compression) | [LZ11](lz11/README.md) |
| `.sz` | Google Snappy compression | [snzip](https://github.com/kubo/snzip) | [Snappy / .sz](snappy/README.md) |
| `.iwa` | Apple iWork Snappy framing | [snzip](https://github.com/kubo/snzip) | [IWA](iwa/README.md) |
| `.fastlz` | FastLZ, byte-aligned LZ77 | [FastLZ](https://github.com/ariya/FastLZ) | [FastLZ](fastlz/README.md) |

## General characteristics

- The formats listed here are lossless compression formats.
- Compression does not provide encryption. None of these formats is a cryptographic cipher.
- GNU `tar` does not provide native compression switches for these formats. Use the relevant format tool separately, or combine it with TAR through a pipeline where the tool supports standard input and output.
- A repository may provide a library or source-code utility rather than a ready-to-run Linux executable. Check each project's build and release information.
- Extensions are clues, not definitive format identification. In particular, `.szs` is used for other Nintendo file structures too and does not always indicate Yaz0 data.

## Similarity to MozLZ4

Yaz0, MIO0, PRS, IWA, and LZ11 are useful comparisons to MozLZ4 because they are associated with application- or platform-specific data formats rather than being general-purpose archive formats. Their framing, metadata, and intended use differ, so they should not be treated as interchangeable.

## Documentation status

The individual pages are initial reference stubs. They identify the format and its associated project; detailed format specifications, verified commands, build instructions, compatibility notes, and test samples can be added as research progresses.
