# Yaz0 / SZS

Yaz0 is Nintendo's LZ77-family compression format, used from the Nintendo 64 era through GameCube, Wii, 3DS, Wii U, and Switch-era games. It is a single compressed stream, not an archive: it stores no filenames, timestamps, or directory structure. When a `.szs` file contains an archive, that archive (for example a Wii U8 archive) is the *payload* inside the Yaz0 stream.

## Format structure

<details>
<summary>Show Format structure</summary>

Yaz0 starts with a 16-byte header. Header fields are big-endian in canonical Nintendo data.

| Offset | Size | Meaning |
|---|---|---|
| `0x00` | 4 | Magic: ASCII `Yaz0` (`59 61 7A 30`) |
| `0x04` | 4 | Decompressed size, unsigned 32-bit big-endian |
| `0x08` | 4 | Alignment hint / reserved, usually `0` in older files |
| `0x0C` | 4 | Reserved, usually `0` |

The alignment field describes alignment wanted for the decompressed buffer in contexts that use it. It does not mean the compressed file itself sits at that alignment.

After the header, flag bytes control eight items each, most-significant bit first:

- Bit `1`: one literal byte follows.
- Bit `0`: one back-reference follows.

Back-references copy from already-produced output. Distance is 1–4096 bytes, stored as `distance - 1` in 12 bits. Match length is 3–273 bytes, in two forms:

- **Short form (2 bytes, lengths 3–17):** first byte holds `length - 2` in its high nibble and the high 4 bits of `distance - 1` in its low nibble; second byte holds the low 8 bits of `distance - 1`.
- **Long form (3 bytes, lengths 18–273):** first byte's high nibble is `0`, low nibble holds the high bits of `distance - 1`; second byte holds the low bits; third byte holds `length - 18`.

Copies may overlap the destination, so a distance-1 match repeats the previous byte. Decoding stops when the header's decompressed size has been produced. There is no checksum and no compressed-size field, so trailing padding or container data after the stream is the caller's responsibility.

</details>

## Identification & tools

<details>
<summary>Show Identification & tools</summary>

### Identification and the `.szs` ambiguity

Do not assume every `.szs` file contains Yaz0-compressed data. Identify the actual structure before selecting a decoder:

- Starts with `Yaz0`: a Yaz0 stream. Decompress first, then identify the inner payload.
- Starts with `Yaz1`: the Yaz1 variant (see [Compatibility](#compatibility)).
- Starts with an archive magic such as U8 or SARC: an uncompressed archive that happens to carry a `.szs` name.
- Some modding tools also produce Yaz0-header files with a foreign payload (for example BZip2 or LZMA under a Yaz0-like header). Even the magic is therefore not absolute proof in modding contexts; validate with a bounded decompression and check the output size matches the header.

The `.yaz0` extension is a much stronger hint than `.szs`, but the header check is still the real test.

### Tools

FastYZ and TrueYZ are two versions of the same Yaz0 tooling by the same author, with different goals:

- [FastYZ](https://github.com/aboood40091/FastYZ) — the fast implementation: very fast C/C++ Yaz0 compressor and decompressor, adapted from FastLZ. Greedy parsing, so speed over compression ratio, and its compressed bytes are not necessarily the same choices Nintendo's original encoder would make. Output is valid standard Yaz0 and byte-identical regardless of host endianness.
- [TrueYZ](https://github.com/aboood40091/TrueYZ) — the byte-accurate version: it reproduces Nintendo's original encoder (reconstructed from the found source behaviour) byte for byte. It is an **encoder only** with no decompression mode; pair it with FastYZ for decompression and round-trip checks.

Both produce Yaz0 streams that decompress to exactly the same data. The difference is in the compressed bytes themselves: TrueYZ matches the original encoder's choices, FastYZ makes faster, usually larger ones.
- [AuroraLib.Compression](https://github.com/Venomalia/AuroraLib.Compression) — managed C# library with an `auracomp` command-line tool; supports Yaz0/Yaz1 and big- and little-endian variants.

</details>

## Install (as package)

<details>
<summary>Show Install (as package)</summary>

FastYZ/TrueYZ themselves are built from source (Build section). These cover that build, plus the .NET runtime for the `auracomp` alternative (matching the build you downloaded: `auracomp_net10`, `auracomp_net8`, or `auracomp_net6`). Strip `premake` if you use the plain GCC build, and strip the .NET runtime if you do not use `auracomp`. CachyOS may already have most packages you need in its repositories, unlike vanilla Arch, so check `pacman` first. One combined command per distribution; strip out anything you already have or do not need (`--needed` also makes pacman skip up-to-date installed packages).

**Arch / CachyOS**

Pacman:
```bash
sudo pacman -S --needed base-devel git premake dotnet-runtime-10.0
```

AUR:
Not needed: all of these are in the official Arch/CachyOS repositories (`dotnet-runtime-8.0` is available too), and FastYZ/TrueYZ have no AUR package.

**Fedora 44**

DNF:
```bash
sudo dnf install gcc make git premake dotnet-runtime-10.0
```

**Ubuntu**

APT:
```bash
sudo apt update && sudo apt install build-essential git dotnet-runtime-10.0
```

Ubuntu has no `premake5` package; use the plain GCC build above, or download a premake5 binary. Use `dotnet-runtime-8.0` instead on older Ubuntu releases or for an `auracomp_net8` build.

</details>

## Build

<details>
<summary>Show Build</summary>

### FastYZ

The library is just `fastyz.c` and `fastyz.h` dropped into a project. The CLI builds with [premake5](https://premake.github.io/):

```bash
git clone https://github.com/aboood40091/FastYZ.git
cd FastYZ
premake5 gmake
make -C build config=Release_x64
```

The executable lands in `bin/Release/x64` for that configuration. A plain compiler invocation also works, since the CLI is two C files:

```bash
gcc -O2 -o fastyz fastyz.c fastyz_cli.c
```

### TrueYZ

Build the same way as FastYZ (premake5, then `make -C build config=Release_x64`):

```bash
git clone https://github.com/aboood40091/TrueYZ.git
cd TrueYZ
premake5 gmake
make -C build config=Release_x64
```

### AuroraLib.Compression (`auracomp`) — alternative

Download a cross-platform `auracomp` build from the [releases page](https://github.com/Venomalia/AuroraLib.Compression/releases) and install the matching .NET runtime (`auracomp_net10`, `auracomp_net8`, or `auracomp_net6`; the `net472` build is Windows-only).

</details>

## Usage

<details>
<summary>Show Usage</summary>

### FastYZ

```bash
# Compress (creates ./file.bin.yaz0)
fastyz ./file.bin

# Compress with explicit mode and output name
fastyz -c ./file.bin -o ./output.szs

# Decompress (creates ./file, removing the .yaz0 extension)
fastyz ./file.yaz0

# Decompress with explicit mode and output name
fastyz -d ./file.szs -o ./raw.bin

# Overwrite an existing output file
fastyz -f ./file.bin
```

Options are `-c` (force compression), `-d` (force decompression), `-o <file>`, `-f`/`--force`, `-h`/`--help`, and `-v`/`--version`. Without `-c`/`-d`, the mode is auto-detected from the `.yaz0`/`.szs`/`.carc` extension or the `Yaz0` magic; for ambiguous files, pass the mode explicitly. The tool refuses to overwrite an existing output without `-f`, refuses to write output over its own input, and removes a partially written output if the write fails.

### TrueYZ

```bash
# Compress (creates ./file.bin.yaz0)
trueyz ./file.bin

# Compress with a custom output name
trueyz ./file.bin -o ./output.szs

# Store alignment hint 32 in the Yaz0 header
trueyz -a 32 ./file.bin
```

Options are `-o <file>`, `-a <n>` (alignment hint), `-f`/`--force`, `-h`/`--help`, and `-v`/`--version`.

### AuroraLib.Compression (`auracomp`) — alternative

```bash
# Decompress (format auto-detection)
auracomp -d -in "./input.szs" -out "./output.bin"

# Compress as canonical big-endian Yaz0
auracomp -c -in "./input.bin" -out "./output.szs" -algo "Yaz0" -endian "Big"

# Identify a file
auracomp -mime -in "./input.szs"
```

</details>

## TAR workflow

<details>
<summary>Show TAR workflow</summary>

Yaz0 compresses a single stream and stores no filenames, so for a directory, archive with TAR first and compress the `.tar` file, like the MozLZ4 workflow:

```bash
# Archive a directory, then compress the archive
tar cf ./archive.tar ./dir/
fastyz -c ./archive.tar -o ./archive.tar.szs

# Decompress, then extract
fastyz -d ./archive.tar.szs -o ./archive.tar
tar xf ./archive.tar
```

Use `trueyz ./archive.tar -o ./archive.tar.szs` instead of FastYZ when the compressed bytes must match Nintendo's original encoder. Verify the decompressed `.tar` (for example with `tar tf ./archive.tar`) before deleting the `.szs` or the intermediate archive.

</details>

## Notes & info

<details>
<summary>Show Notes & info</summary>

### What byte-exact encoding means

Any conforming Yaz0 encoder produces a stream every Yaz0 decoder accepts, but encoders choose different literals, match lengths, and distances, so the compressed bytes differ for the same input. FastYZ output is valid Yaz0, just usually larger and byte-different from Nintendo's.

TrueYZ makes the stronger claim: it reproduces Nintendo EAD/EPD's in-house Yaz0 encoder output byte for byte, as used since the 3DS era. In practice that means decompressing an unmodified Nintendo-produced `.szs` and recompressing it with TrueYZ should give back the exact original file, which makes clean diffs possible when only one asset changed. Do not generalize this to every historical Yaz0 file: older Nintendo 64/GameCube/Wii-era and third-party encoders may parse differently.

The trade-off is speed. On the TrueYZ project's own benchmark (40 representative *New Super Mario Bros. U* archives), TrueYZ reached a 26.66% ratio at about 32 MB/s, while FastYZ reached 35.82% at about 572 MB/s. Use FastYZ for bulk or build-system compression, TrueYZ when exact bytes matter.

### Compatibility

- **Yaz1:** identical payload algorithm, different magic (`Yaz1`, used for Nintendo 64DD data). Support depends on whether the decoder checks the magic strictly.
- **Yay0 and MIO0:** related Nintendo formats, but they separate flag, copy, and literal data into sections and use different headers and match encoding. Not interchangeable with Yaz0. See [MIO0](../mio0/README.md).
- **LZ10/LZ11:** different header, opposite flag polarity, different token encoding. Not interchangeable. See [LZ11](../lz11/README.md).
- **Little-endian variants:** some tools can read/write Yaz0 with little-endian header fields. Canonical Nintendo data is big-endian; only use little-endian when the target format is known to need it.
- **Archive-aware tools:** Wiimm's `wszst` understands SZS archives (U8 and friends) and can normalize or create archives, so it is not a pure raw-stream codec like FastYZ. Use it when you want archive handling, not as a drop-in replacement for arbitrary binary data.

### Notes and limitations

- **No integrity check:** there is no checksum. Verify round trips yourself, for example `cmp` the decompressed output against the original before deleting intermediates.
- **Size limits:** maximum copy distance is 4096 bytes and maximum match length is 273 bytes, which caps the ratio on data with long-range repeats.
- **Header fields can matter:** generic decoders ignore the alignment/reserved fields, but specific game loaders may not. When recompressing for a game, preserve the original alignment hint (TrueYZ `-a`).
- **Tested example:** FastYZ v1.1.0 built with GCC on Ubuntu 24.04 round-tripped a 120,120-byte sample (`fastyz -c` then `fastyz -d`, verified with `cmp`); the output started with the `Yaz0` magic and a big-endian decompressed size, as documented above.

</details>
