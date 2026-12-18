# LZ11

LZ11 is Nintendo's extended LZ77-family compression format, used in various Nintendo DS and Wii games. It extends the older LZ10 format with variable-length back-reference tokens, allowing much longer matches. It is a single compressed stream, not an archive.

## Format structure

<details>
<summary>Show Format structure</summary>

LZ11 starts with a 4-byte header. There is no magic string, compressed-size field, checksum, or end marker.

| Offset | Size | Meaning |
|---|---|---|
| `0x00` | 1 | Compression type byte: `0x11` |
| `0x01` | 3 | Decompressed size, unsigned 24-bit little-endian |

After the header comes a sequence of flag bytes. Each flag byte controls up to eight tokens, most-significant bit first:

- Bit `0`: one literal byte follows.
- Bit `1`: one back-reference token follows.

Note the flag polarity: LZ11 uses `0 = literal`, `1 = match`, which is the opposite of Yaz0 and MIO0. Mixing this up is an easy way to write a decoder that produces garbage.

All back-reference forms encode a 12-bit displacement; the actual copy distance is `displacement + 1`, range 1–4096. The first token byte's high nibble selects the form:

| High nibble | Token size | Match length |
|---|---|---|
| `0x2`–`0xF` | 2 bytes | `high nibble + 1`, range 3–16 |
| `0x0` | 3 bytes | 8-bit count field + 17, range 17–272 |
| `0x1` | 4 bytes | 16-bit count field + 273, range 273–65,792 |

Copies may overlap the destination, as usual for LZ77; copy byte-by-byte when the length exceeds the distance. Decoding stops when the declared decompressed size has been produced, so trailing bytes are padding or belong to a container/next asset. Some encoders pad the stream to a 4-byte boundary with `0xFF`; treat that as an encoder/container convention, not a format requirement.

The standard header cannot represent decompressed data larger than `0xFFFFFF` bytes (16 MiB − 1). Some later LZ11 streams exceed that limit; use an implementation that explicitly supports those files rather than assuming the ordinary 4-byte header interpretation is sufficient.

</details>

## Identification & tools

<details>
<summary>Show Identification & tools</summary>

### Identification

Identification is weak: the first byte must be `0x11` and the next three bytes form a plausible little-endian decompressed size, but there is no distinctive magic, and random data can start with `0x11`. Robust identification means bounded trial decompression:

1. Every token stays inside the input.
2. Every distance is no greater than the number of bytes already output.
3. Output ends exactly at the declared decompressed size.
4. Any trailing bytes are only expected padding or belong to a known container.

The `.lz11` extension (and the generic `.lz` some tools use) is a hint, not proof.

### Tools

- [AuroraLib.Compression](https://github.com/Venomalia/AuroraLib.Compression) — managed C# library with an `auracomp` command-line tool; LZ11 is in the Nintendo package. Supports format auto-detection, identification, and scanning larger files for compressed streams.
- [nlzss11](https://pypi.org/project/nlzss11/) — Python library for LZ11 compression/decompression, including files larger than `0xFFFFFF`. Library only, no CLI.
- [magical/nlzss](https://github.com/magical/nlzss) — Python 3 implementation of LZ10/LZ11 compression and decompression. Its own README calls the compression CLI "spotty", so verify commands against the checked-out revision before scripting them.

</details>

## Install (as package)

<details>
<summary>Show Install (as package)</summary>

These cover both routes below: the .NET runtime for the `auracomp` release download (matching the build you downloaded: `auracomp_net10`, `auracomp_net8`, or `auracomp_net6`), and Python for the nlzss11 library. Strip the half for the route you are not using. CachyOS may already have most packages you need in its repositories, unlike vanilla Arch, so check `pacman` first. One combined command per distribution; strip out anything you already have or do not need (`--needed` also makes pacman skip up-to-date installed packages).

**Arch / CachyOS**

Pacman:
```bash
sudo pacman -S --needed dotnet-runtime-10.0 python python-pip
```

AUR:
Not needed: all of these are in the official Arch/CachyOS repositories (`dotnet-runtime-8.0` is available too), and `auracomp` has no AUR package.

**Fedora 44**

DNF:
```bash
sudo dnf install dotnet-runtime-10.0 python3 python3-pip
```

**Ubuntu**

APT:
```bash
sudo apt update && sudo apt install dotnet-runtime-10.0 python3 python3-venv python3-pip
```

Use `dotnet-runtime-8.0` instead on older Ubuntu releases or for an `auracomp_net8` build.

</details>

## Build

<details>
<summary>Show Build</summary>

### AuroraLib.Compression (`auracomp`)

Download a cross-platform `auracomp` build from the [releases page](https://github.com/Venomalia/AuroraLib.Compression/releases) and install the matching .NET runtime (`auracomp_net10`, `auracomp_net8`, or `auracomp_net6`; the `net472` build is Windows-only).

### nlzss11 (Python library)

```bash
pip3 install nlzss11
```

</details>

## Usage

<details>
<summary>Show Usage</summary>

### AuroraLib.Compression (`auracomp`)

```bash
# Decompress (format auto-detection)
auracomp -d -in "./input.lz11" -out "./output.bin"

# Compress as LZ11
auracomp -c -in "./input.bin" -out "./output.lz11" -algo "LZ11"

# Identify a file
auracomp -mime -in "./input.bin"

# Scan a larger file for compressed streams
auracomp -decompress -in "./input.bin" -out "./output_folder" -scan
```

Current `auracomp` also exposes `-wram` (VRAM-vs-WRAM distance handling for LZ10/LZ11/LZ40/LZ60) and `-legacymode` (compatibility with older/simpler decoders). When targeting a constrained Nintendo decoder, check whether those matter instead of assuming every valid generic LZ11 stream is accepted by every game routine.

### nlzss11 (Python library)

```python
import nlzss11

with open("./input.lz11", "rb") as f:
    data = f.read()

print(nlzss11.get_uncompressed_size(data))
raw = nlzss11.decompress(data)
packed = nlzss11.compress(raw, level=7)  # levels 6-9
```

`nlzss11.decompress_unsafe()` assumes well-formed input; do not use it on untrusted data.

</details>

## TAR workflow

<details>
<summary>Show TAR workflow</summary>

LZ11 compresses a single stream and stores no filenames, so for a directory, archive with TAR first and compress the `.tar` file, like the MozLZ4 workflow:

```bash
# Archive a directory, then compress the archive
tar cf ./archive.tar ./dir/
auracomp -c -in "./archive.tar" -out "./archive.tar.lz11" -algo "LZ11"

# Decompress, then extract
auracomp -d -in "./archive.tar.lz11" -out "./archive.tar"
tar xf ./archive.tar
```

Keep the standard header limit in mind: the uncompressed `.tar` must fit the 24-bit decompressed-size field (under 16 MiB) unless your encoder and decoder both support the extended-size variant. Verify the decompressed `.tar` (for example with `tar tf ./archive.tar`) before deleting intermediates.

</details>

## Notes & info

<details>
<summary>Show Notes & info</summary>

### Compatibility

- **LZ10:** same 4-byte header shape and 4096-byte window, but type byte `0x10`, fixed 2-byte back-references, and maximum match length 18. LZ10 and LZ11 streams are not interchangeable, and an LZ10 decoder must not be assumed to decode LZ11 just because a particular stream uses short matches.
- **Yaz0/Yay0/MIO0:** header, flag polarity/layout, stream separation, endianness, and match encoding all differ. Not interchangeable. See [Yaz0 / SZS](../yaz0/README.md) and [MIO0](../mio0/README.md).
- **Encoder output is not canonical:** different encoders produce different valid streams for the same input. Only compare compressed bytes when a tool explicitly claims byte-exact encoding for a specific target.

### Notes and limitations

- **Weak identification:** one type byte plus a size. Always validate by decompression before trusting a candidate block.
- **No integrity check:** no checksum and no compressed length. Verify the output size matches the header and `cmp` round trips before deleting intermediates.
- **Limits:** maximum copy distance 4096 bytes; standard decompressed-size limit `0xFFFFFF` bytes.
- **Padding and extended-size handling** are implementation/container concerns; preserve them when recompressing for a specific game.

</details>
