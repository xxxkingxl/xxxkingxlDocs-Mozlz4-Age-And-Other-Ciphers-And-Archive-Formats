# Snappy / .sz

Snappy is Google's fast LZ77-family compression format. It prioritizes speed over ratio and has no entropy-coding stage. Two layers matter here: the **raw Snappy block format**, and the **framed format** (`.sz`) that wraps raw blocks in chunks for streaming and integrity checking. The `snzip` tool produces framed `.sz` files by default, gzip-style.

## Format structure

<details>
<summary>Show Format structure</summary>

### Raw Snappy block

A raw block has no magic and no checksum:

- It starts with the uncompressed length as a little-endian base-128 varint (maximum 2^32 − 1).
- Literal and copy elements follow. Each element starts with a tag byte whose low two bits select the type: `00` literal, `01` copy with length 4–11 and 11-bit offset, `10` copy with length 1–64 and 16-bit little-endian offset, `11` copy with length 1–64 and 32-bit little-endian offset.
- Literal lengths up to 60 store `length - 1` in the tag's upper six bits; longer literals use tag values 60–63 to signal that 1–4 little-endian length bytes follow.
- Offset zero is encodable but illegal; offsets must not reach before the start of the output. Copy length may exceed the offset, producing run-length repetition.
- There is no end marker: decoding ends when the declared uncompressed length has been produced and the input is consumed.

### Framed format (`.sz`)

The framed format wraps raw blocks in chunks. Each chunk is a 1-byte type, a 3-byte little-endian data length, then the chunk data. A valid stream starts with the stream-identifier chunk:

```text
ff 06 00 00 73 4e 61 50 70 59
                 s  N  a  P  p  Y
```

| Chunk type | Meaning |
|---|---|
| `0xff` | Stream identifier, exactly `sNaPpY`; may recur and should then be ignored if valid |
| `0x00` | Compressed data: 4-byte masked CRC-32C, then a raw Snappy block |
| `0x01` | Uncompressed data: 4-byte masked CRC-32C, then literal data |
| `0xfe` | Padding, skipped |
| `0x02`–`0x7f` | Reserved unskippable; a decoder must error |
| `0x80`–`0xfd` | Reserved skippable; a decoder must skip |

One compressed or uncompressed chunk represents at most 65,536 uncompressed bytes. The CRC is CRC-32C of the uncompressed chunk data, masked by rotating right 15 bits and adding `0xa282ead8`, stored little-endian. There is no EOF chunk; the stream ends at end of file. The recommended identification is the `.sz` extension and MIME type `application/x-snappy-framed`, though neither was officially registered.

</details>

## Identification & tools

<details>
<summary>Show Identification & tools</summary>

### Identification

- Framed `.sz`: check for the 10-byte stream identifier above. That is strong identification.
- Raw Snappy: no magic at all. Identification needs context plus a trial decode that consumes the input exactly and produces the declared length.
- Extension alone is unreliable: `.sz` may be current or old framing (see [Interoperability](#interoperability)), and `.snappy` is used by Hadoop and legacy Java framings. Prefer header detection, and specify the format explicitly for raw data.

### Tools

- [snzip](https://github.com/kubo/snzip) — gzip-like CLI built on Google's libsnappy. Since snzip 1.0.0 its default output is the official framed format (called `framing2` in snzip). It also reads/writes several legacy Snappy framings via `-t`.
- [google/snappy](https://github.com/google/snappy) — the reference C++ library, if you need to embed Snappy rather than use a CLI.

</details>

## Install (as package)

<details>
<summary>Show Install (as package)</summary>

CachyOS may already have most packages you need in its repositories, unlike vanilla Arch, and `snzip` is one of them, so check `pacman` first there.

**Arch / CachyOS**

Pacman (CachyOS):
```bash
sudo pacman -S snzip
```

AUR:
```bash
paru -S snzip
```

Use the AUR package on vanilla Arch, where `snzip` is not in the official repositories.

**Fedora 44**

DNF (build dependencies; build snzip as below):
```bash
sudo dnf install gcc make git autoconf automake libtool snappy-devel
```

**Ubuntu**

APT (build dependencies; build snzip as below):
```bash
sudo apt update && sudo apt install build-essential git autoconf automake libtool libsnappy-dev
```

</details>

## Build

<details>
<summary>Show Build</summary>

### snzip

Then build snzip from a release tarball or a Git checkout:

```bash
git clone https://github.com/kubo/snzip.git
cd snzip
./autogen.sh
./configure
make
make install
```

If libsnappy is installed outside `/usr` or `/usr/local`, point configure at it: `./configure --with-snappy=/path/to/snappy-prefix`. Check your distribution's repositories before assuming a ready-made `snzip` package exists.

</details>

## Usage

<details>
<summary>Show Usage</summary>

### Compress and decompress

Like gzip, snzip **deletes input files by default**. Use `-k` to keep them or `-c` to write to standard output.

```bash
# Compress to framed .sz (deletes ./file.tar)
snzip ./file.tar

# Compress and keep the original
snzip -k ./file.tar

# Compress to stdout / from stdin
snzip -c ./file.tar > ./file.tar.sz
tar cf - ./dir/ | snzip > ./archive.tar.sz

# Decompress (format auto-detected from the header)
snzip -d ./file.tar.sz
snunzip ./file.tar.sz
snzip -k -d ./file.tar.sz

# Decompress to stdout
snzcat ./file.tar.sz > ./file.tar
snzip -dc ./archive.tar.sz | tar xf -
```

### Integrity test

snzip has no gzip-style `-t` test option: `-t` selects the **file format**. To verify a framed file (including its chunk CRCs), decompress it and discard the output:

```bash
snzcat ./file.tar.sz > /dev/null
```

### Explicit format selection

```bash
snzip -t framing2 ./file.tar        # current official framing (the default)
snzip -t raw ./file.tar             # raw block, no framing
snzip -t raw -d ./file.tar.sz       # raw needs explicit -t; no magic to detect
snzip -t hadoop-snappy ./file_name  # Hadoop framing
```

Raw compression from a pipe needs the uncompressed size up front, because a raw block declares its total length first:

```bash
cat ./file.tar | snzip -t raw -s "$(stat -c %s ./file.tar)" > ./file.tar.raw
```

Other options: `-h` help, `-s size` raw input size, `-b`/`-B` internal block size, `-R`/`-W` buffer sizes. Check `snzip -h` on your exact build before scripting flags.

</details>

## TAR workflow

<details>
<summary>Show TAR workflow</summary>

Snappy compresses a single stream and stores no filenames, so for a directory, archive with TAR first — snzip supports standard input/output, so this works as a pipeline like the MozLZ4 workflow:

```bash
# Archive and compress in one pipeline
tar cf - ./dir/ | snzip > ./archive.tar.sz

# Decompress and extract in one pipeline
snzip -dc ./archive.tar.sz | tar xf -
```

The file-based equivalent is `tar cf ./archive.tar ./dir/` followed by `snzip -k ./archive.tar`. Verify the archive before deleting intermediates, for example `snzcat ./archive.tar.sz | tar tf -` to list its contents without extracting.

</details>

## Notes & info

<details>
<summary>Show Notes & info</summary>

### Interoperability

These all contain raw Snappy blocks, but their wrappers differ and are generally **not interchangeable**:

| snzip `-t` name | Identification | Notes |
|---|---|---|
| `framing2` | `ff 06 00 00 73 4e 61 50 70 59` | Current official framing; snzip default; `.sz` |
| `framing` | `ff 06 00 73 4e 61 50 70 59` | Old framing draft, 2-byte chunk lengths; also `.sz` |
| `raw` | No magic | Explicit `-t raw` needed both ways |
| `hadoop-snappy` | Big-endian length-prefixed blocks | Hadoop framing; default block size 256 KiB, adjustable with `-b` |
| `snzip` | `SNZ` magic | Obsolete pre-framing snzip-native format |
| `snappy-java` | `\x82SNAPPY\0` header | Legacy snappy-java framing |
| `snappy-in-java` | `snappy\0` header | Legacy snappy-in-java framing |

When exchanging files, say which framing you mean — "Snappy" alone is ambiguous, and a decoder for one wrapper will not necessarily read another.

### Notes and limitations

- **Speed over ratio:** no Huffman/entropy stage, so Snappy output is usually larger than DEFLATE-based formats. It shines where CPU time matters more than size.
- **Raw format has no safety net:** no magic, checksum, filename, or timestamp. Prefer framed `.sz` for files.
- **CRC is not security:** CRC-32C detects many corruptions but is not authentication or encryption. Compression is not encryption; see the [age guide](../../encryption/age/README.md) for actual encryption.
- **No stored metadata:** framed `.sz` does not embed the original filename or timestamps. snzip preserves filesystem attributes on the output file where it can, but that metadata is not in the stream.
- **Tested example:** snzip 1.0.5 built against libsnappy on Ubuntu 24.04 round-tripped a 120,120-byte sample (`snzip -k -c` then `snzip -dc`, verified with `cmp`); the output started with the `ff 06 00 00 73 4e 61 50 70 59` stream identifier, as documented above.

</details>
