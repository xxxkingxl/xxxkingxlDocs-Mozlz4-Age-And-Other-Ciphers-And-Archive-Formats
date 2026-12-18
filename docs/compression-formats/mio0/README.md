# MIO0

MIO0 is an early Nintendo 64 LZ77-family compression format, used in games including *Super Mario 64* and *Mario Kart 64*. Unlike Yaz0's single interleaved stream, MIO0 separates layout bits, back-references, and literal bytes into different sections of one block.

## Contents

- [Format structure](#format-structure)
- [Identification](#identification)
- [Tools](#tools)
- [Build and usage](#build-and-usage)
- [TAR workflow](#tar-workflow)
- [Compatibility](#compatibility)
- [Notes and limitations](#notes-and-limitations)

## Format structure

MIO0 starts with a 16-byte header. In canonical Nintendo 64 data the fields after the magic are big-endian 32-bit values; some tools also support little-endian variants, so check which one a given block uses.

| Offset | Size | Meaning |
|---|---|---|
| `0x00` | 4 | Magic: ASCII `MIO0` |
| `0x04` | 4 | Decompressed size, unsigned 32-bit |
| `0x08` | 4 | Offset of the compressed (back-reference) data section, relative to the block start |
| `0x0C` | 4 | Offset of the uncompressed (literal) data section, relative to the block start |

Immediately after the header, at offset `0x10`, come the layout/control bits, packed most-significant bit first:

- Bit `1`: copy the next literal byte from the literal-data section.
- Bit `0`: read the next 16-bit back-reference from the back-reference section.

The usual layout is therefore: header, layout bits, padding up to the back-reference section offset, back-reference data, then literal data. Each back-reference is 16 bits:

- `length = high 4 bits + 3` (range 3–18)
- `distance = low 12 bits + 1` (range 1–4096)

Copies may overlap the destination and must be performed byte-by-byte. Decoding stops when the output reaches the header's decompressed size. There is no compressed-size field, checksum, or end marker.

Alignment expectations vary by game. The header is 4-byte aligned in the games documented by the community; *Super Mario 64* aligns MIO0 blocks to 16-byte boundaries, and the back-reference section offset is normally 4-byte aligned. Treat exact padding/alignment as game- and decoder-specific unless the target is known.

## Identification

For a standalone block:

- It starts with ASCII `MIO0`.
- The decompressed size and both section offsets are plausible and point inside the block.
- Trial decompression produces exactly the declared size without invalid distances or out-of-bounds section reads.

Inside a larger Nintendo 64 asset or ROM it is harder:

- **Magic scanning gives false positives.** The bytes `MIO0` can occur inside other data; validate every candidate structurally before trusting it.
- **Prefer structural references.** In *Super Mario 64* level scripts, command `0x18` decompresses MIO0 data into a RAM segment and `0x1A` does the same for texture/segment data, while `0x17` copies uncompressed data. A script reference is much stronger evidence than a magic match.
- **Block end is not stored.** Because there is no compressed-size field, finding where a block ends (and the next asset begins) needs external context or careful accounting of how many layout, back-reference, and literal bytes decoding consumed.
- **ROM byte order matters.** Z64 (big-endian), V64 (byte-swapped), and N64 (little-endian) images can hide the magic and header until the image is normalized.
- **Magic may not be checked.** Some original game code does not verify the `MIO0` signature at all, so a referenced block can be MIO0 even with a damaged or absent magic — and a magic match alone does not prove a valid block.

## Tools

- [AuroraLib.Compression](https://github.com/Venomalia/AuroraLib.Compression) — managed C# library with an `auracomp` command-line tool. MIO0 is in the Nintendo package; big- and little-endian variants are supported, and the tool can scan a larger file for compressed streams.
- [sm64tools](https://github.com/queueRAM/sm64tools) — MIT-licensed *Super Mario 64* ROM-hacking tool collection containing `libmio0` and a standalone `mio0` compressor/decompressor, plus ROM-level tools that decompress and repack MIO0 blocks in place.

## Build and usage

### Install dependencies by distribution

The `auracomp` tool itself is a release download (below); these install its .NET runtime, matching the build you downloaded (`auracomp_net10`, `auracomp_net8`, or `auracomp_net6`). CachyOS may already have most packages you need in its repositories, unlike vanilla Arch, so check `pacman` first.

**Arch / CachyOS**

Pacman:
```bash
sudo pacman -S dotnet-runtime-10.0
```

AUR:
Not needed: `dotnet-runtime-10.0` (and `dotnet-runtime-8.0`) are in the official Arch/CachyOS repositories, and `auracomp` has no AUR package.

**Fedora 44**

DNF:
```bash
sudo dnf install dotnet-runtime-10.0
```

**Ubuntu**

APT:
```bash
sudo apt update && sudo apt install dotnet-runtime-10.0
```

Use `dotnet-runtime-8.0` instead on older Ubuntu releases or for an `auracomp_net8` build.

Building sm64tools from source instead needs a C toolchain, CMake, and git:

**Arch / CachyOS**

Pacman:
```bash
sudo pacman -S base-devel git cmake
```

AUR:
Not needed: these are in the official Arch/CachyOS repositories, and sm64tools has no AUR package.

**Fedora 44**

DNF:
```bash
sudo dnf install gcc make cmake git
```

**Ubuntu**

APT:
```bash
sudo apt install build-essential cmake git
```

### AuroraLib.Compression (`auracomp`)

Download a cross-platform `auracomp` build from the [releases page](https://github.com/Venomalia/AuroraLib.Compression/releases) and install the matching .NET runtime (`auracomp_net10`, `auracomp_net8`, or `auracomp_net6`; the `net472` build is Windows-only).

```bash
# Decompress (format auto-detection)
auracomp -d -in "./input.mio0" -out "./output.bin"

# Compress as canonical big-endian MIO0
auracomp -c -in "./input.bin" -out "./output.mio0" -algo "MIO0" -endian "Big"

# Identify a file
auracomp -mime -in "./input.mio0"

# Scan a ROM or asset for compressed streams
auracomp -decompress -in "./game.z64" -out "./output_folder" -scan
```

Use `-endian "Little"` only when the target is known to use the little-endian variant; Nintendo 64 data is big-endian.

### sm64tools

Build from source with the included `Makefile` or `CMakeLists.txt`:

```bash
git clone https://github.com/queueRAM/sm64tools.git
cd sm64tools
make
```

Check the built standalone `mio0` tool's own help output for its exact syntax before scripting it. The ROM-level tools are documented upstream:

```bash
# Decompress MIO0 blocks into an extended SM64 ROM
sm64extend ./sm64.z64

# With padding/alignment/fill options
sm64extend -p 64 -a 16 -f ./sm64.z64

# Pack MIO0 blocks back; -c also compresses blocks
sm64compress -c ./sm64.z64
```

These are *Super Mario 64* ROM tools, not generic standalone converters: `sm64extend` accepts Z64, V64, and N64 ROM inputs, decompresses MIO0 blocks into the extended area, and rewrites `0x18` level commands to `0x17`. Work on a copy of the ROM, not the original.

## TAR workflow

MIO0 compresses a single block and stores no filenames, so for a directory, archive with TAR first and compress the `.tar` file, like the MozLZ4 workflow:

```bash
# Archive a directory, then compress the archive
tar cf ./archive.tar ./dir/
auracomp -c -in "./archive.tar" -out "./archive.tar.mio0" -algo "MIO0" -endian "Big"

# Decompress, then extract
auracomp -d -in "./archive.tar.mio0" -out "./archive.tar"
tar xf ./archive.tar
```

This is a generic file workflow; it does not make the result a valid Nintendo 64 game asset. For game data, alignment and placement still have to match the target game. Verify the decompressed `.tar` (for example with `tar tf ./archive.tar`) before deleting intermediates.

## Compatibility

- **Yay0:** structurally closest, since it also separates flag, copy, and lookback sections — but the magic, header-field meanings, and match-length encoding differ. Not interchangeable.
- **Yaz0:** interleaved flag/literal/back-reference stream with a different header. Not interchangeable. See [Yaz0 / SZS](../yaz0/README.md).
- **LZ10/LZ11:** different header and interleaved token stream. Not interchangeable. See [LZ11](../lz11/README.md).
- Match limits differ a lot between these relatives: MIO0 matches are at most 18 bytes, versus 273 for Yaz0 and up to 65,792 for LZ11. Similar LZ77 ancestry does not imply stream compatibility.

## Notes and limitations

- **No integrity check:** no checksum and no compressed size. Verify decompressed output size against the header, and `cmp` round trips before deleting intermediates.
- **Embedded blocks need context:** without script references or known offsets, extraction from a ROM is heuristic.
- **Alignment can matter to the game:** a block that decompresses fine in a generic tool can still be wrong for a specific loader if its alignment or padding differs from what that game expects.
- **Extension is a clue only:** `.mio0` is a naming convention for extracted blocks; the magic plus structural validation is the real identification.
