# age File Encryption Guide

A practical guide to encrypting files and TAR archives with [`age`](https://age-encryption.org/), including an optional streaming workflow using `mozlz4`.

## Contents

- [Requirements](#requirements)
- [Create an age key pair](#create-an-age-key-pair)
- [Encrypt and decrypt a file](#encrypt-and-decrypt-a-file)
- [Use passphrase encryption](#use-passphrase-encryption)
- [Stream a TAR archive through mozlz4 and age](#stream-a-tar-archive-through-mozlz4-and-age)
- [Security and usage notes](#security-and-usage-notes)
- [Quick CLI reference](#quick-cli-reference)

## Requirements

Install `age` and make sure the `age` and `age-keygen` commands are available in your shell.

The streaming examples additionally require:

- `tar`
- `mozlz4`, with support for reading from standard input and writing to standard output using the options shown below
- Bash, for the `pipefail` setting

> **Note:** The `mozlz4` commands below assume your particular build supports `-` for standard input/output. Test the arguments with a small sample before relying on the complete pipeline.

## Create an age key pair

Generate a private key:

```bash
age-keygen -o ./.ageprivkey
```

Derive and save its matching public key:

```bash
age-keygen -y ./.ageprivkey -o ./.agepubkey
```

- `.ageprivkey` is your **private identity**. Keep it secret and make a secure backup.
- `.agepubkey` contains your **public recipient key**. It can be shared with people or devices that need to encrypt files for you.

Anyone with the public key can encrypt data for its owner. Only someone with the matching private key can decrypt it.

## Encrypt and decrypt a file

### Encrypt with a public-key file

```bash
age -R ./.agepubkey -o ./archive.tar.mozlz4.age ./archive.tar.mozlz4
```

### Decrypt with the matching private key

```bash
age -d -i ./.ageprivkey -o ./archive.tar.mozlz4 ./archive.tar.mozlz4.age
```

## Use passphrase encryption

`age` can encrypt a file using an interactively entered passphrase.

### Encrypt

```bash
age -p -o ./archive.tar.mozlz4.age ./archive.tar.mozlz4
```

### Decrypt

```bash
age -d -o ./archive.tar.mozlz4 ./archive.tar.mozlz4.age
```

The decryption command prompts for the passphrase when the encrypted file uses passphrase encryption.

## Stream a TAR archive through mozlz4 and age

This workflow packages files with TAR, compresses the TAR stream with `mozlz4`, and then encrypts the compressed stream with `age`.

The order matters:

1. `tar` packages the selected files and directories.
2. `mozlz4` compresses the TAR stream.
3. `age` encrypts the compressed data.

### Enable pipeline error reporting

In Bash, run this once in the shell session before using the pipelines:

```bash
set -o pipefail
```

This makes a pipeline return a failure status if one of its commands fails, rather than reporting only the status of the final command.

### Create an encrypted archive

```bash
tar -cf - ./dir/ ./file.ext | mozlz4 -z - - | age -R ./.agepubkey -o ./archive.tar.mozlz4.age
```

### Decrypt and extract into the current directory

```bash
age -d -i ./.ageprivkey ./archive.tar.mozlz4.age | mozlz4 -x - - | tar -xf -
```

### Extract into a specific directory

```bash
age -d -i ./.ageprivkey ./archive.tar.mozlz4.age | mozlz4 -x - - | tar -xf - -C ./path/
```

`-C DIRECTORY` is a TAR option that selects the extraction directory; it is not an `age` option. Create the destination directory first if it does not already exist.

## Security and usage notes

- **Protect your private key.** Anyone who obtains it may be able to decrypt archives encrypted for that key. Keep it secret and maintain a secure backup.
- **Do not lose your private key or passphrase.** Data encrypted only for that key or passphrase cannot be recovered without it.
- **Keep secrets out of command arguments.** `age` does not provide a normal inline-password command-line option. Interactive passphrase entry avoids placing the passphrase in shell history or ordinary process listings.
- **Compress before encrypting.** Compression should happen before encryption because encrypted data generally does not compress effectively.
- **Understand the tools' roles.** `tar` packages files, `mozlz4` compresses/decompresses the TAR stream, and `age` encrypts/decrypts the data.
- **File extensions are conventions.** `.age` is the conventional `age` suffix. `.tar.mozlz4.age` is a descriptive filename choice for this particular archive format; the suffix itself does not determine the file contents.
- **Test the streaming workflow first.** Confirm that your `mozlz4` build accepts the shown standard-input/standard-output arguments using a small test archive.

## Quick CLI reference

### General syntax

```bash
age [flags] [input]
age-keygen [flags]
```

`age` reads from the named input file, or from standard input when no input file is supplied. Use `-o` to select an output file; otherwise, output is written to standard output.

### Key management

| Command / argument | Meaning |
|---|---|
| `age-keygen -o FILE` | Generate a private identity (key) file. |
| `age-keygen -y FILE` | Derive and print the public key matching a private identity. |
| `age-keygen -y FILE -o OUTPUT` | Save the matching public key to a file. |

### Encryption

| Argument | Meaning |
|---|---|
| `-r RECIPIENT` | Encrypt for the specified public-key recipient. |
| `-R FILE` | Read public-key recipients from a file. |
| `-p` | Encrypt using an interactively entered passphrase. |
| `-o FILE` | Write the encrypted output to a file. |

Examples:

```bash
age -R ./.agepubkey -o ./archive.tar.mozlz4.age ./archive.tar.mozlz4
age -p -o ./archive.tar.mozlz4.age ./archive.tar.mozlz4
```

### Decryption

| Argument | Meaning |
|---|---|
| `-d` | Decrypt the input. |
| `-i FILE` | Read a private identity (key) from a file. |
| `-o FILE` | Write the decrypted output to a file. |

Examples:

```bash
age -d -i ./.ageprivkey -o ./archive.tar.mozlz4 ./archive.tar.mozlz4.age
age -d -o ./archive.tar.mozlz4 ./archive.tar.mozlz4.age
```

The second example prompts for the passphrase when the input is passphrase-encrypted.
