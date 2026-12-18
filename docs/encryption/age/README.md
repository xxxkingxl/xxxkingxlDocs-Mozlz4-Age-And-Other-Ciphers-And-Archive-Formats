# age File Encryption Guide

A practical guide to encrypting and decrypting files with [`age`](https://age-encryption.org/).

## Contents

- [Requirements](#requirements)
- [Create an age key pair](#create-an-age-key-pair)
- [Encrypt and decrypt a file](#encrypt-and-decrypt-a-file)
- [Use passphrase encryption](#use-passphrase-encryption)
- [Security and usage notes](#security-and-usage-notes)
- [Quick CLI reference](#quick-cli-reference)
- [Related integration guide](#related-integration-guide)

## Requirements

Install `age` and make sure the `age` and `age-keygen` commands are available in your shell.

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
age -R ./.agepubkey -o ./file.ext.age ./file.ext
```

### Decrypt with the matching private key

```bash
age -d -i ./.ageprivkey -o ./file.ext ./file.ext.age
```

## Use passphrase encryption

`age` can encrypt a file using an interactively entered passphrase.

### Encrypt

```bash
age -p -o ./file.ext.age ./file.ext
```

### Decrypt

```bash
age -d -o ./file.ext ./file.ext.age
```

The decryption command prompts for the passphrase when the encrypted file uses passphrase encryption.

## Security and usage notes

- **Protect your private key.** Anyone who obtains it may be able to decrypt files encrypted for that key. Keep it secret and maintain a secure backup.
- **Do not lose your private key or passphrase.** Data encrypted only for that key or passphrase cannot be recovered without it.
- **Keep secrets out of command arguments.** Use interactive passphrase entry rather than putting secrets in shell history or ordinary process listings.
- **File extensions are conventions.** `.age` is the conventional suffix; the suffix itself does not determine or validate the file contents.
- **Use a separate integration guide for pipelines.** For TAR + MozLZ4 compression followed by age encryption, see the [TAR + MozLZ4 + age integration guide](../../integrations/age-mozlz4/README.md).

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
age -R ./.agepubkey -o ./file.ext.age ./file.ext
age -p -o ./file.ext.age ./file.ext
```

### Decryption

| Argument | Meaning |
|---|---|
| `-d` | Decrypt the input. |
| `-i FILE` | Read a private identity (key) from a file. |
| `-o FILE` | Write the decrypted output to a file. |

Examples:

```bash
age -d -i ./.ageprivkey -o ./file.ext ./file.ext.age
age -d -o ./file.ext ./file.ext.age
```

The second example prompts for the passphrase when the input is passphrase-encrypted.

## Related integration guide

- [TAR + MozLZ4 + age](../../integrations/age-mozlz4/README.md) — stream a TAR archive through MozLZ4 compression and age encryption.
