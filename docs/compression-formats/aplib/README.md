# aPLib

aPLib is Jørgen Ibsen's pure-LZ compression library, based on the algorithm from his aPACK executable packer. It is known for a very small decompressor and a good ratio for a simple LZ format. It is a raw compression stream meant to be embedded in another file or container, not a self-describing archive format like ZIP or 7z: the `.aplib` extension is a local naming convention, not proof of a standard file container.

## Format structure

<details>
<summary>Show Format structure</summary>

### Raw stream

A raw aPLib stream has no magic, filename, original size, or checksum. It is a bit stream interleaved with byte-aligned literal/parameter bytes:

1. The first byte is always a literal, stored as-is.
2. After that, control/tag bits select operations.
3. The stream ends with an explicit end marker, so a decoder that starts at the correct offset does not inherently need the compressed length.

| Prefix bits | Meaning |
|---|---|
| `0` | Literal: copy one following byte |
| `10` | Normal match: gamma-coded offset/length information, with a remembered/reused last offset in some cases |
| `110` | Short match: following byte holds a 7-bit offset and 1-bit length selector, length 2–3; a zero offset is the end-of-stream marker |
| `111` | Single-byte copy: 4-bit offset; offset `0` emits a zero byte |

There are no compression levels in the raw format itself. Different compressors produce different valid streams for the same input; for example, an optimal parser can squeeze out a few percent more than a greedy one while remaining compatible with regular aPLib decompressors.

### Optional `AP32` wrapper

The official library's safe wrapper (`aPsafe_pack()` / `aPsafe_depack()`) prepends a 24-byte header:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | Tag: ASCII `AP32` (`41 50 33 32`) |
| 4 | 4 | Header size, normally 24 |
| 8 | 4 | Packed size |
| 12 | 4 | CRC32 of packed data |
| 16 | 4 | Original/unpacked size |
| 20 | 4 | CRC32 of original data |

Fields are 32-bit values, little-endian in practice. The safe depacker checks the packed CRC, decompresses, then checks the unpacked CRC. Always establish whether a given file/tool uses the raw stream or the `AP32` wrapper before choosing a decoder — they are not interchangeable unless the decoder explicitly detects and strips the header.

</details>

## Identification & tools

<details>
<summary>Show Identification & tools</summary>

### Identification

Headered data is easy: look for `41 50 33 32 18 00 00 00` (`AP32` plus a header size of 24), then sanity-check that the sizes fit the containing file, the CRC32 values match, and decompression reaches the end marker producing exactly the stored original size.

Raw/headerless data has no reliable magic. Identification is contextual or trial-decompression based. One well-known heuristic: because the first byte is literal and early literals stay visible, an aPLib-compressed Windows PE starting `4D 5A 90 00` (`MZ\x90\x00`) commonly becomes `4D 38 5A 90`, so `M8Z` indicates aPLib-compressed PE data. That is not a general aPLib magic, and absence of `AP32` proves nothing.

### Tools

- [aPLib official site](https://www.ibsensoftware.com/products_aPLib.html) — the original library package, including precompiled libraries (COFF, ELF, ELF64, OMF, DLL), C/asm decompression source, and the `appack` example compressor. Licensing is freeware with redistribution conditions, not a normal permissive open-source license; read it before redistributing.
- [apultra](https://github.com/emmanuel-marty/apultra) — open-source optimal-parser compressor producing standard aPLib output, typically a few percent smaller than the original example compressor. Portable C, CLI plus library.
- Python `aplib` package — pure-Python decompression-only module handling both raw and `AP32`-headered data, with strict checking and a default unpacked-size limit. A safe choice for untrusted samples.

</details>

## Install (as package)

<details>
<summary>Show Install (as package)</summary>

apultra is built from source (Build section). These cover that build, plus Python for the Python decompressor. Strip the Python packages if you do not use it. CachyOS may already have most packages you need in its repositories, unlike vanilla Arch, so check `pacman` first. One combined command per distribution; strip out anything you already have or do not need (`--needed` also makes pacman skip up-to-date installed packages).

**Arch / CachyOS**

Pacman:
```bash
sudo pacman -S --needed base-devel git python python-pip
```

AUR:
Not needed: all of these are in the official Arch/CachyOS repositories, and apultra has no AUR package.

**Fedora 44**

DNF:
```bash
sudo dnf install gcc make git python3 python3-pip
```

**Ubuntu**

APT:
```bash
sudo apt update && sudo apt install build-essential git python3 python3-venv python3-pip
```

</details>

## Build

<details>
<summary>Show Build</summary>

### apultra (compress and decompress)

```bash
git clone https://github.com/emmanuel-marty/apultra.git
cd apultra
make CC=gcc
```

The upstream Makefile defaults to Clang; `CC=gcc` avoids requiring it. This builds `apultra` and `libapultra.a`.

### Python decompression

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install aplib
```

</details>

## Usage

<details>
<summary>Show Usage</summary>

### apultra (compress and decompress)

```bash
# Compress (default mode), checking the resulting stream
./apultra -c ./sample.bin ./sample.bin.aplib

# Decompress
./apultra -d ./sample.bin.aplib ./sample.out.bin

# Verify the round trip
cmp ./sample.bin ./sample.out.bin
```

Note that `-c` here means "check the resulting stream after compressing", not "compress" — compression is the default mode and `-d` selects decompression. Other options include `-w <size>` (maximum window size), `-D <file>` (dictionary), `-b` (backwards mode), and `-v` (verbose). Dictionary and backwards modes are tool/application modes: their output is not a plain standalone aPLib stream for a generic decoder unless the decoder setup matches. Run `./apultra --help` on your exact build before scripting flags.

### Official `appack` example

The official package's example CLI (not to be confused with the separate aPACK executable packer) uses:

```bash
appack c ./sample.bin ./sample.bin.aplib
appack d ./sample.bin.aplib ./sample.out.bin
```

Check whether your build writes the raw stream or the `AP32` safe wrapper by inspecting the first bytes of its output; the example is described as using the safe-wrapper functions.

### Python decompression

```python
import aplib

with open("./sample.bin.aplib", "rb") as f:
    packed = f.read()

data = aplib.decompress(packed)                  # raw or AP32, auto-detected
data = aplib.decompress(packed, headered=False)  # force raw interpretation
```

</details>

## TAR workflow

<details>
<summary>Show TAR workflow</summary>

aPLib compresses a single stream and stores no filenames, so for a directory, archive with TAR first and compress the `.tar` file, like the MozLZ4 workflow:

```bash
# Archive a directory, then compress the archive
tar cf ./archive.tar ./dir/
./apultra -c ./archive.tar ./archive.tar.aplib

# Decompress, then extract
./apultra -d ./archive.tar.aplib ./archive.tar
tar xf ./archive.tar
```

apultra writes a raw headerless stream, so the file carries no original size or checksum; the `.tar` inside is what restores names and structure. Verify the decompressed `.tar` (for example with `tar tf ./archive.tar`) before deleting intermediates.

</details>

## Notes & info

<details>
<summary>Show Notes & info</summary>

### Compatibility

- apultra output is standard aPLib and decodes with ordinary aPLib decompressors.
- Raw-stream decoders must know the exact starting offset. Extra size fields or application headers before the stream break decoding if they are included by mistake.
- `AP32`-wrapped and raw data need matching decoders, unless the decoder auto-detects the header like the Python module does.
- aPACK-packed executables are a related executable-packing format, not simply "a file with `.aplib` data"; do not treat them as interchangeable.
- Unsafe depackers assume valid input and may crash or write out of bounds on corrupt data. Prefer safe variants with explicit source/destination lengths, or the Python module's strict mode, for untrusted samples.

### Notes and limitations

- **No archive features:** no filenames, timestamps, permissions, or multiple files. Combine with TAR first if you need those, and keep the wrapper question (raw vs `AP32`) explicit.
- **Raw format has no safety net:** no checksum or original-size field. The `AP32` wrapper adds both, but with 32-bit fields it is not a modern extensible container.
- **Identification of headerless streams is heuristic.** Keep context with extracted samples.
- **Incompressible data expands:** the official maximum packed size is roughly `input + input/8 + 64` bytes, before any wrapper.
- **Tested example:** apultra v1.4.8 built with GCC on Ubuntu 24.04 round-tripped a 120,120-byte sample (`apultra -c` then `apultra -d`, verified with `cmp`); its output was a raw headerless stream (no `AP32` tag), as documented above.

</details>
