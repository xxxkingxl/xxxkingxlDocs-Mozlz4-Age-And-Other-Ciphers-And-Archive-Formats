# TAR + MozLZ4 + age Integration

A guide to combining TAR archiving, Mozilla LZ4 (MozLZ4) compression, and [`age`](https://age-encryption.org/) encryption in a streaming workflow.

This document focuses on the combined workflow. For the individual tools, see the [age guide](../../encryption/age/README.md) and the [MozLZ4 guide](../../compression-formats/mozlz4/README.md).

## Overview & tools

<details>
<summary>Show Overview & tools</summary>

### How the pipeline works

The tools are chained in this order:

1. `tar` packages the selected files and directories into an archive stream.
2. `mozlz4` compresses the TAR stream.
3. `age` encrypts the compressed data.

On extraction, the order is reversed: decrypt, decompress, then extract.

Compressing before encryption is important because encrypted data generally does not compress effectively.

### Requirements

- `tar`
- A `mozlz4` build that supports standard input and standard output using `-`
- `age` and `age-keygen`
- Bash, for the `pipefail` setting

The compression option differs between the x64 and ARM64 MozLZ4 builds used in these examples:

| Build | Compression option |
|---|---|
| x64 | `-z` |
| ARM64 | `-c` |

Check the help output for your exact build. In particular, verify its handling of standard input/output before relying on a long pipeline.

</details>

## Usage

<details>
<summary>Show Usage</summary>

### Prepare age keys

If you do not already have an age identity and recipient key, create them:

```bash
age-keygen -o ./.ageprivkey
age-keygen -y ./.ageprivkey -o ./.agepubkey
```

- `.ageprivkey` is the private identity used for decryption. Keep it secret and back it up securely.
- `.agepubkey` contains the public recipient key used for encryption. It can be shared with whoever needs to encrypt data for you.

See the [age guide](../../encryption/age/README.md) for passphrase encryption and further key-management details.

### Enable pipeline error reporting

In Bash, run this once before using the pipelines:

```bash
set -o pipefail
```

This causes a pipeline to report a failure if an earlier command fails, rather than reporting only the exit status of the final command.

### Create an encrypted archive

#### x64 MozLZ4 build

```bash
tar -cf - ./dir/ ./file.ext | mozlz4 -z - - | age -R ./.agepubkey -o ./archive.tar.mozlz4.age
```

#### ARM64 MozLZ4 build

```bash
tar -cf - ./dir/ ./file.ext | mozlz4 -c - - | age -R ./.agepubkey -o ./archive.tar.mozlz4.age
```

The pipeline writes the encrypted result to `archive.tar.mozlz4.age` without creating an intermediate TAR or unencrypted MozLZ4 file.

### Decrypt, decompress, and extract

To extract into the current directory:

```bash
age -d -i ./.ageprivkey ./archive.tar.mozlz4.age | mozlz4 -x - - | tar -xf -
```

To extract into a specific directory:

```bash
age -d -i ./.ageprivkey ./archive.tar.mozlz4.age | mozlz4 -x - - | tar -xf - -C ./path/
```

Create the destination directory first if it does not exist. The `-C` option belongs to TAR; it selects the directory where the archive is extracted.

</details>

## Notes & info

<details>
<summary>Show Notes & info</summary>

### Security and operational notes

- Protect `.ageprivkey`. Anyone who obtains the private identity may be able to decrypt archives encrypted for its matching public key.
- Do not lose the private key. Data encrypted for that identity cannot be recovered without it.
- The pipeline streams plaintext between processes. The intermediate data is not written as an unencrypted file by these commands, but it does pass through process pipes on the local system.
- Keep the order as TAR → MozLZ4 → age when creating an archive, and age → MozLZ4 → TAR when extracting.
- Test the exact MozLZ4 binary and its stdin/stdout arguments with a small archive before using the pipeline for important data.
- The filename extension is descriptive. `.tar.mozlz4.age` indicates the intended sequence of formats, but the extension itself does not validate the contents.


</details>
