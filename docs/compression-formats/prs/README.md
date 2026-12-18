# PRS

PRS is Sega's LZ77-style compression format, used in games from the Saturn and Dreamcast era onward, including *Phantasy Star Online* and later titles. The raw stream is headerless: no magic, original size, filename, timestamp, or checksum. A `.prs` file is usually just the compressed payload, and game-specific containers may wrap it with their own headers.

## Format structure

<details>
<summary>Show Format structure</summary>

PRS is a bitstream of interleaved control bytes and payload bytes. Control bits are consumed least-significant bit first from each control byte; when its eight bits are exhausted, the next stream byte becomes a new control byte. Commands, in the order their bits are read:

| Bits read | Meaning | Payload |
|---|---|---|
| `1` | Literal | One literal byte |
| `0`, `0`, then two size bits | Short copy | One offset byte |
| `0`, `1` | Long copy | Two-byte little-endian packed offset/size word, sometimes an extra length byte |

Some documentation writes the long-copy opcode as `01` because it lists bits in a different visual order. The decoder order is: first bit `0`, second bit `1`.

**Short copy:** length is `2 + two-bit value`, so 2–5 bytes. The following byte encodes a negative offset from −256 to −1, i.e. a backward distance of 1–256 bytes. Copies may overlap the destination, giving run-length behaviour.

**Long copy:** a signed 16-bit little-endian word follows. Its low three bits hold `length - 2` for lengths 3–9; the remaining upper 13 bits encode the negative offset, a backward distance of 1–8192 bytes. If the three length bits are zero, an extra length byte follows (its interpretation is variant-dependent, see below). A long-copy word of `0x0000` is the stream terminator.

### Variants

There are two main variants, and the stream itself does not say which one it is:

- **Legacy:** Saturn/Dreamcast era, for example *Phantasy Star Online*, *Sonic Adventure*, and *NiGHTS Into Dreams*.
- **Modern:** post-Dreamcast, for example *Phantasy Star Universe* and *Phantasy Star Online 2*.

The concrete difference is the extended long-copy length byte: Legacy decodes it as `byte + 1` (lengths 1–256), Modern as `byte + 10` (lengths 10–265). The same stream can therefore decode to different lengths under the two variants, and the variant cannot be detected from the buffer alone — it has to come from knowing which game the data belongs to.

Some libraries additionally support big-endian PRS. Do not assume a platform mapping (for example "GameCube means big-endian") without checking the specific game or tool. Also note that container markers are not PRS magic: for example, compressed GameCube REL files in *Sonic Adventure* documentation carry a `SaCompGC` container marker around the payload.

</details>

## Identification & tools

<details>
<summary>Show Identification & tools</summary>

### Identification

Usually a `.prs` file is identified only by its extension and game context. There are no magic bytes to check. A trial decoder can validate that every copy distance refers to already-produced output, that the stream reaches the `0x0000` terminator, and that nothing is truncated — but that is heuristic identification: random data can sometimes parse as PRS, and the Legacy/Modern ambiguity remains even for a perfectly valid stream.

### Tools

- [prs-rs](https://github.com/Sewer56/prs-rs) — Rust library with C/C# bindings and a `prs-rs-cli` command-line tool; Linux x64 CLI release archives are provided. Check which Legacy/Modern convention your build implements before trusting it on a specific game's data.
- [ages-prs](https://github.com/HybridEidolon/rust-ages-prs) — Rust library with explicit Legacy and Modern encoders/decoders (`LegacyPrsEncoder`, `ModernPrsDecoder`, and friends). Library only, no CLI. This is the clearest option when the variant matters.
- [AuroraLib.Compression](https://github.com/Venomalia/AuroraLib.Compression) — managed C# library; its Sega package claims PRS with big- and little-endian variants, and the `auracomp` CLI can identify and scan files.

</details>

## Install (as package)

<details>
<summary>Show Install (as package)</summary>

prs-rs-cli is a Cargo build (Build section). These cover that build, plus the .NET runtime for the `auracomp` alternative (matching the build you downloaded: `auracomp_net10`, `auracomp_net8`, or `auracomp_net6`). Strip the .NET runtime if you do not use `auracomp`. CachyOS may already have most packages you need in its repositories, unlike vanilla Arch, so check `pacman` first. One combined command per distribution; strip out anything you already have or do not need (`--needed` also makes pacman skip up-to-date installed packages).

**Arch / CachyOS**

Pacman:
```bash
sudo pacman -S --needed base-devel git rust dotnet-runtime-10.0
```

AUR:
Not needed: all of these are in the official Arch/CachyOS repositories (`dotnet-runtime-8.0` is available too), and prs-rs has no AUR package.

**Fedora 44**

DNF:
```bash
sudo dnf install gcc make git cargo dotnet-runtime-10.0
```

**Ubuntu**

APT:
```bash
sudo apt update && sudo apt install build-essential git cargo dotnet-runtime-10.0
```

Use `dotnet-runtime-8.0` instead on older Ubuntu releases or for an `auracomp_net8` build.

</details>

## Build

<details>
<summary>Show Build</summary>

### prs-rs-cli

Build the CLI from source with Cargo for the `--target` examples below. The Linux release archive on the [prs-rs releases page](https://github.com/Sewer56/prs-rs/releases) (checked: 2.0.3) only accepts `--source` and works in place, deleting the original:

```bash
git clone https://github.com/Sewer56/prs-rs.git
cd prs-rs
cargo build --release --manifest-path src/Cargo.toml -p prs-rs-cli
```

### AuroraLib.Compression (`auracomp`) — alternative

Download a cross-platform `auracomp` build from the [releases page](https://github.com/Venomalia/AuroraLib.Compression/releases) and install the matching .NET runtime (`auracomp_net10`, `auracomp_net8`, or `auracomp_net6`; the `net472` build is Windows-only).

</details>

## Usage

<details>
<summary>Show Usage</summary>

### prs-rs-cli

```bash
# Compress
prs-rs-cli compress --source ./input.bin --target ./input.bin.prs

# Decompress
prs-rs-cli decompress --source ./input.bin.prs --target ./input.bin

# Test
prs-rs-cli test --source ./input.bin
```

**Warning:** if `--target` is omitted, the CLI writes beside the source and deletes the original. Always pass `--target` unless that is really what you want. Directory sources are also supported.

### AuroraLib.Compression (`auracomp`) — alternative

```bash
# Decompress (format auto-detection)
auracomp -d -in "./input.prs" -out "./output.bin"

# Identify a file
auracomp -mime -in "./input.prs"
```

Because PRS has no magic, auto-detection is necessarily heuristic; prefer specifying the format/variant explicitly when the tool allows it and the source game is known.

</details>

## TAR workflow

<details>
<summary>Show TAR workflow</summary>

PRS compresses a single headerless stream and stores no filenames, original size, or variant marker, so for a directory, archive with TAR and pipe the archive through PRS as one combo, like the MozLZ4 workflow. prs-rs-cli has no dedicated stdin/stdout mode, so the pipe goes through `/dev/stdin` and `/dev/stdout` (Linux):

```bash
# Archive and compress in one pipeline
tar cf - ./dir/ | prs-rs-cli compress --source /dev/stdin --target ./archive.tar.prs

# Decompress and extract in one pipeline
prs-rs-cli decompress --source ./archive.tar.prs --target /dev/stdout | tar xf -
```

Always pass `--target`; without it, prs-rs-cli deletes the source file. Because the stream carries no metadata, keep note of which PRS variant (Legacy or Modern) produced the file alongside it. Verify before extracting for real, for example `prs-rs-cli decompress --source ./archive.tar.prs --target /dev/stdout | tar tf -` to list the contents.

</details>

## Notes & info

<details>
<summary>Show Notes & info</summary>

### Compatibility

- **Legacy vs Modern** streams are not safely interchangeable: extended-length copies decode differently. Match the variant to the game.
- **Endianness variants** exist in some libraries; the common form reads the long-copy word little-endian.
- **Containers:** a `.prs` payload may sit inside a game-specific container with its own header. Strip or handle the container first; feeding container bytes to a PRS decoder produces garbage or errors.
- PRS is not interchangeable with the Nintendo formats in this section (Yaz0, MIO0, LZ11), despite the shared LZ77 ancestry. See [Yaz0 / SZS](../yaz0/README.md), [MIO0](../mio0/README.md), and [LZ11](../lz11/README.md).

### Notes and limitations

- **No metadata at all:** no integrity check, original length, or variant marker. Keep the source-game context with extracted files, or the variant question becomes unanswerable later.
- **Window limit:** maximum backward distance is about 8 KiB.
- **Expansion on incompressible data:** eight literals need eight payload bytes plus one control byte, roughly 12.5% overhead before the terminator.
- **Decoder safety:** decoders must bounds-check copy distances; historical or unsafe decoders may read before the output buffer on malformed data. Use a maintained decoder for untrusted samples, and verify round trips with `cmp` before deleting intermediates.

</details>
