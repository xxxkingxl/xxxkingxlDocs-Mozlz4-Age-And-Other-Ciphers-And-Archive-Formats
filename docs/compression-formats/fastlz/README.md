# FastLZ

FastLZ is Ariya Hidayat's MIT-licensed, byte-aligned LZ77 block compressor, written in portable ANSI C. It prioritizes speed over ratio. A raw FastLZ block is meant to be embedded in another file or container; it is not a self-describing archive format, and the `.fastlz` extension is a local naming convention rather than proof of a standard container.

## Format structure

<details>
<summary>Show Format structure</summary>

### Raw block

FastLZ compresses one block at a time. A raw block has no magic, no stored original length, no checksum, and no explicit end marker beyond consuming the supplied compressed length. The level is encoded in the first instruction: the first instruction is always a literal run, and its top three bits are `000` for a level 1 block or `001` for a level 2 block. A decoder therefore needs the compressed block length and a maximum output size from outside the block; it cannot discover the original size from the block alone.

**Level 1** is the fastest mode, intended especially for short data: 8 KiB sliding window, literal runs of 1–32 bytes, short matches of length 3–8, and long matches of length 9–264, both with 13-bit back-reference offsets (distances 1–8192).

| Instruction | Opcode layout | Meaning |
|---|---|---|
| Literal run | `000LLLLL` + literals | Copy `L + 1` literal bytes, 1–32 total |
| Short match | `MMMRRRRR RRRRRRRR` | Copy `M + 2` bytes, length 3–8, from back-reference `R` |
| Long match | `111RRRRR MMMMMMMM RRRRRRRR` | Copy `M + 9` bytes, length 9–264, from back-reference `R` |

Here `R = 0` means "start copying at the last output byte", `R = 1` the second-to-last, and so on.

**Level 2** is slightly slower and usually gives a better ratio. It extends level 1 with far-distance matches, reaching roughly 73,725 bytes back instead of 8192. The same `fastlz_decompress()` function decodes both levels. Upstream's block-format documentation does not fully specify the level 2 encoding, so implementers should treat `fastlz.c` as the reference rather than guessing an opcode table.

API constraints from `fastlz.h`:

- Only levels `1` and `2` exist; use `fastlz_compress_level()` (`fastlz_compress()` without a level is deprecated).
- Minimum input block size is 16 bytes.
- The output buffer must be at least 5% larger than the input and at least 66 bytes; input and output buffers must not overlap.
- Incompressible input can produce output larger than the input.
- `fastlz_decompress()` returns `0` on error, corruption, or insufficient output space.

### The `6pack` example container

The reference repository includes example file tools, `6pack` (compressor) and `6unpack` (decompressor), which wrap FastLZ blocks in their own chunked container. That container is distinct from a raw `.fastlz` block:

- Magic: 8 bytes, `89 36 50 4B 0D 0A 1A 0A` (`0x89 '6' 'P' 'K' CR LF SUB LF`).
- Input is processed in 128 KiB blocks.
- A file-entry chunk stores the shown filename; data chunks carry size/checksum metadata with Adler-32 checksums.
- A block can be stored uncompressed when compression is not useful.
- Common associated extensions are `.6pack` and `.6pk`, but the tool takes an explicit output filename and does not force an extension.

</details>

## Identification & tools

<details>
<summary>Show Identification & tools</summary>

### Identification

- **`6pack` container:** strong identification by the 8-byte magic above; then parse chunks and verify Adler-32 checksums.
- **Raw block:** no reliable magic. Only weak structural checks exist — first byte's top three bits are `000` or `001`, the first literal run fits inside the block, and trial decompression with a known expected output size succeeds and consumes the block exactly. Context (known block lengths, the containing application format, expected decompressed size) is essential.
- **Other wrappers exist:** applications often add their own framing, for example Netty's `FLZ` frame format or a 4-byte little-endian original-length prefix in some bindings. A `.fastlz` file from one ecosystem may not be interchangeable with another unless both are known to be raw blocks or the same wrapper.

### Tools

- [FastLZ](https://github.com/ariya/FastLZ) — the reference implementation: just `fastlz.c` and `fastlz.h`, plus the `6pack`/`6unpack` example tools. MIT licensed, builds with GCC, Clang, Visual Studio, TinyCC, and many other compilers/architectures.
- Language bindings exist for Rust, Python, JavaScript, Ruby, and Lua, and FastLZ is available through vcpkg. Binding outputs may add length prefixes or expose different level arguments, so verify a binding's byte format against raw reference blocks before assuming interchangeability.

</details>

## Install (as package)

<details>
<summary>Show Install (as package)</summary>

FastLZ and its `6pack`/`6unpack` example tools are built from source (Build section). CachyOS may already have most packages you need in its repositories, unlike vanilla Arch, so check `pacman` first.

**Arch / CachyOS**

Pacman:
```bash
sudo pacman -S base-devel git
```

AUR:
Not needed: `base-devel` and `git` are in the official Arch/CachyOS repositories, and FastLZ has no AUR package.

**Fedora 44**

DNF:
```bash
sudo dnf install gcc make git
```

**Ubuntu**

APT:
```bash
sudo apt update && sudo apt install build-essential git
```

</details>

## Build

<details>
<summary>Show Build</summary>

### `6pack` / `6unpack` example tools

```bash
git clone https://github.com/ariya/FastLZ.git
cd FastLZ
make -C examples CC=gcc
```

This builds `examples/6pack` and `examples/6unpack`.

</details>

## Usage

<details>
<summary>Show Usage</summary>

### Library

Drop `fastlz.c` and `fastlz.h` into your project; there is no build system to run. The core API:

```c
int fastlz_compress_level(int level, const void* input, int length, void* output);
int fastlz_decompress(const void* input, int length, void* output, int maxout);
```

Remember to store the original length (and ideally a checksum) in your own container: the raw block does not carry either.

### `6pack` / `6unpack` example tools

```bash
# Compress, level 1 (faster) or level 2 (better ratio)
./examples/6pack -1 ./sample.bin ./sample.bin.6pk
./examples/6pack -2 ./sample.bin ./sample.bin.6pk

# Decompress: extracts using the stored filename, into the current directory
mkdir -p ./out
cp ./sample.bin.6pk ./out/
(cd ./out && ../examples/6unpack ./sample.bin.6pk)

# Verify the round trip
cmp ./sample.bin ./out/sample.bin
```

**Warning:** `6unpack` takes only the archive filename and extracts under the stored name. Run it in a scratch/output directory, especially for archives you did not create yourself, so it cannot overwrite files in your working directory.

</details>

## TAR workflow

<details>
<summary>Show TAR workflow</summary>

A raw FastLZ block stores no filenames, original size, or checksum, so for a directory, archive with TAR first and compress the `.tar` file with the `6pack` example container, like the MozLZ4 workflow:

```bash
# Archive a directory, then compress the archive
tar cf ./archive.tar ./dir/
./examples/6pack -2 ./archive.tar ./archive.tar.6pk

# Decompress in a scratch directory (6unpack uses the stored filename), then extract
mkdir -p ./out
cp ./archive.tar.6pk ./out/
(cd ./out && ../examples/6unpack ./archive.tar.6pk)
tar xf ./out/archive.tar
```

Remember that `.6pk` is the example container, not a raw `.fastlz` block; anyone receiving the file needs `6unpack` or a compatible decoder. Verify the decompressed `.tar` (for example with `tar tf ./out/archive.tar`) before deleting intermediates.

</details>

## Notes & info

<details>
<summary>Show Notes & info</summary>

### Compatibility

- Level 1 and level 2 raw blocks are both decoded by the reference `fastlz_decompress()`.
- Raw blocks, `6pack` archives, Netty `FLZ` frames, and length-prefixed binding outputs are different containers. Do not conflate them.
- FastLZ is not LZ4, LZF, Snappy, or zlib, despite the similar byte-aligned LZ77 design. Blocks are not interchangeable. See [Snappy / .sz](../snappy/README.md) for the closest relative in this section.
- Embedded copies in games and engines may use modified block splitting or application headers; always check the containing format first. FastYZ, the Yaz0 tool in [Yaz0 / SZS](../yaz0/README.md), is adapted from FastLZ's strategy but produces Yaz0, not FastLZ blocks.

### Notes and limitations

- **No archive features in raw form:** no filenames, timestamps, permissions, or multiple files; no integrity check or original-size field either. Use an outer container/checksum if those matter.
- **Tiny inputs need care:** the reference compressor API requires at least 16 input bytes; smaller data needs special handling or a wrapper that stores it raw.
- **Ratio is traded for speed:** upstream's enwik8 illustration puts FastLZ at 54.2% of original size versus 42.3% for zlib `-1` and 36.5% for zlib `-9`, while being much faster. Do not use it on already-compressed data such as images or video.
- **`6pack` is an example, not a standard:** do not promise broad third-party support for `.6pk` files.
- **Tested example:** `6pack`/`6unpack` built with GCC on Ubuntu 24.04 round-tripped a 120,120-byte sample at level 2 (verified with `cmp`); the archive started with the documented `89 36 50 4B 0D 0A 1A 0A` magic.

</details>
