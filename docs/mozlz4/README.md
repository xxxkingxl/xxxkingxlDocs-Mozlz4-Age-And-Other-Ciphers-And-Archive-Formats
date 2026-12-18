# Mozilla LZ4 (MozLZ4) Guide

A practical guide to using `mozlz4` to compress and decompress files, including TAR archives.

## Contents

- [What MozLZ4 is](#what-mozlz4-is)
- [Requirements and compatibility](#requirements-and-compatibility)
- [Compress a TAR archive](#compress-a-tar-archive)
- [Decompress and extract a TAR archive](#decompress-and-extract-a-tar-archive)
- [Windows workflow](#windows-workflow)
- [Using MozLZ4 with age](#using-mozlz4-with-age)
- [Notes and limitations](#notes-and-limitations)

## What MozLZ4 is

MozLZ4 is Mozilla's LZ4-based compressed data format. It is used by Mozilla applications for some stored data, including Firefox files with extensions such as `.jsonlz4`.

A `.mozlz4` file is not the same thing as a standard LZ4 frame. It uses Mozilla-specific framing, so a tool needs explicit MozLZ4 support to read or write it.

The `mozlz4` utility covered by these examples handles the compression layer. It does **not** create or extract directory archives by itself:

- `tar` packages files and directories into an archive.
- `mozlz4` compresses or decompresses the data stream.
- `age` can optionally encrypt the resulting compressed archive.

This guide uses `.tar.mozlz4` for a TAR archive compressed with MozLZ4. The extension is descriptive; it does not change the file format.

## Requirements and compatibility

- A `mozlz4` build that supports the MozLZ4 format.
- `tar` for packaging and extracting directory trees.
- On Windows, 7-Zip can be used to create or extract the intermediate TAR archive.

### Command-line option differences

The command option used to request compression differs between the x64 and ARM64 builds used for these examples:

| Build | Compression option |
|---|---|
| x64 | `-z` |
| ARM64 | `-c` |

The commands below show both forms where relevant. Use the option that matches the build you are running; do not assume the same short option is interchangeable across builds. Check the help output supplied with your particular build if its options differ.

## Compress a TAR archive

### Linux and Android — x64

Stream the TAR archive directly into `mozlz4`, without creating an intermediate `.tar` file:

```bash
tar -cf - ./dir/ ./file.ext | mozlz4 -z - output.tar.mozlz4
```

### Linux and Android — ARM64

```bash
tar -cf - ./dir/ ./file.ext | mozlz4 -c - output.tar.mozlz4
```

In these commands:

- `tar -cf -` writes the archive to standard output.
- The first `-` passed to `mozlz4` represents standard input.
- `output.tar.mozlz4` is the compressed archive file.

Streaming avoids writing an uncompressed TAR archive to disk first.

## Decompress and extract a TAR archive

Decompress the MozLZ4 stream to standard output and pipe it directly to TAR:

```bash
mozlz4 -x archive.tar.mozlz4 - | tar -xf -
```

To extract into a specific directory, use TAR's `-C` option:

```bash
mozlz4 -x archive.tar.mozlz4 - | tar -xf - -C ./path/
```

Create the destination directory first if it does not exist.

The `-x` option requests decompression. The final `-` tells `mozlz4` to write the decompressed data to standard output, which TAR then reads from standard input.

## Windows workflow

The Windows workflow used here relies on an intermediate `.tar` file rather than the direct streaming pipeline.

1. Use 7-Zip to create a TAR archive from the files and directories you want to package.
2. Run the Windows `mozlz4` build to compress that TAR file into a `.tar.mozlz4` file.
3. Confirm that the compressed archive was created successfully.
4. Remove the intermediate `.tar` file only after verifying the output.

For extraction, decompress the `.tar.mozlz4` file back to a `.tar` file, then use 7-Zip to extract the TAR contents.

The exact Windows command-line syntax depends on the Windows build being used; use that build's own help output rather than copying the Linux/Android stream commands.

## Using MozLZ4 with age

MozLZ4 compression can be combined with `age` encryption. Compress first, then encrypt:

```bash
tar -cf - ./dir/ ./file.ext | mozlz4 -z - - | age -R ./.agepubkey -o ./archive.tar.mozlz4.age
```

This example uses the x64-style `-z` compression option. For an ARM64 build, use its `-c` compression option instead:

```bash
tar -cf - ./dir/ ./file.ext | mozlz4 -c - - | age -R ./.agepubkey -o ./archive.tar.mozlz4.age
```

Decrypt, decompress, and extract:

```bash
age -d -i ./.ageprivkey ./archive.tar.mozlz4.age | mozlz4 -x - - | tar -xf -
```

See the [age guide](../age/README.md) for key generation, passphrase encryption, and further details.

## Notes and limitations

- **MozLZ4 is not interchangeable with ordinary LZ4.** Use a tool that explicitly supports Mozilla's format.
- **7-Zip compatibility is limited.** The `.mozlz4` format is not directly handled by the standard 7-Zip workflow described here; use `mozlz4` for the compression layer and 7-Zip for the intermediate TAR archive on Windows.
- **TAR and MozLZ4 do different jobs.** MozLZ4 does not preserve a directory tree by itself; TAR provides the archive structure.
- **Prefer streaming where supported.** Linux and Android can pass TAR data through a pipe, avoiding an intermediate TAR file.
- **Verify before deleting intermediates.** On Windows, keep the TAR file until the compressed output has been checked.
- **Check the build's options.** The x64 and ARM64 builds used here differ in their compression option (`-z` versus `-c`).
