# age File Encryption Guide

A practical guide to encrypting and decrypting files with [`age`](https://age-encryption.org/).

## Overview & tools

<details>
<summary>Show Overview & tools</summary>

### Requirements

Install `age` and make sure the `age` and `age-keygen` commands are available in your shell.

</details>

## Usage

<details>
<summary>Show Usage</summary>

### Create a key pair

<details>
<summary>Show Create a key pair</summary>

Generate a private key, then derive and save its matching public key:

Naming used here is `.privkey` (private) and `.pubkey` (public); the alternative longer forms `.ageprivkey` and `.agepubkey` mean the same.

```bash
age-keygen -o key.privkey
age-keygen -y key.privkey > key.pubkey
```

- `key.privkey` contains your private/secret identity. Keep it here/private, keep it secret, make a secure backup, and never send it to anyone.
- `key.pubkey` contains your public key (starting with `age1...`). That public key is what you send to the other person so they can encrypt files for you.

</details>

### Encrypt with a key

<details>
<summary>Show Encrypt with a key</summary>

The default method is to encrypt **to the receiver's public key**:

```bash
age -r age1... -o ./file.age ./file
age -R key.pubkey -o ./file.age ./file
```

- If someone sent you their public key, encrypt the file for that public key and send them the `.age` file. Only their matching private key can decrypt it.
- If you want to encrypt a file for yourself, use your own public key.
- Your private key is **not** used to encrypt or sign in age, so age does not prove who sent or encrypted the file.
- age does **not** work the other way around: you do not encrypt with the private key for decryption with the public key. Encrypting with a private key so anyone with the public key can open/verify it is signing, not encryption, and age has no signing mode; use a signature tool (e.g. minisign/signify) if sender authentication is needed. In age: the public key encrypts, the matching private key decrypts.
- To encrypt for multiple recipients, repeat `-r` for each recipient public key.

</details>

### Decrypt with a key

<details>
<summary>Show Decrypt with a key</summary>

```bash
age -d -i key.privkey -o ./file ./file.age
```

- This depends on how the file was encrypted: a file encrypted to your public key is decrypted with your matching private key file.
- A file you encrypted to someone else's public key can only be decrypted by them, with their private key. You cannot decrypt it with your private key or your public key.
- A public key alone can never decrypt anything.
- Multiple identity files can be given by repeating `-i`.

</details>

### Password encryption & decryption

<details>
<summary>Show Password encryption & decryption</summary>

`age` can encrypt a file using an interactively entered passphrase. No key pair is needed.

Encrypt (prompts for a passphrase):

```bash
age -p -o ./file.age ./file
```

Decrypt (prompts for the passphrase):

```bash
age -d -o ./file ./file.age
```

Share the passphrase through a different channel than the file itself.

#### Password from file (batchpass)

<details>
<summary>Show Password from file (batchpass)</summary>

Plain `age -p` is interactive only; age has no built-in password-file flag.

With `age-plugin-batchpass` installed in your `PATH`, you can read the passphrase from a file via a file descriptor:

```bash
AGE_PASSPHRASE_FD=3 age -e -j batchpass -o ./file.age ./file 3< ./password.pass
AGE_PASSPHRASE_FD=3 age -d -j batchpass -o ./file ./file.age 3< ./password.pass
```

- A trailing newline in the password file is stripped.
- Keep the password file private (`chmod 600`) and do not commit it.
- An alternative `AGE_PASSPHRASE` environment variable exists, but it can leak via shell history and the process environment, so prefer the file descriptor.
- Upstream recommends native key files instead for scripting where possible.

</details>

</details>

### Quantum-safe examples (-pq)

<details>
<summary>Show Quantum-safe examples (-pq)</summary>

#### Quantum-safe keygen

<details>
<summary>Show Quantum-safe keygen</summary>

```bash
age-keygen -pq -o pq-key.privkey
age-keygen -y pq-key.privkey > pq-key.pubkey
```

- These are hybrid post-quantum keys and need age v1.3.0 or newer (on older versions, use `age-plugin-pq`).
- The public recipient starts with `age1pq1...` and is about 2000 characters long, so prefer using the pubkey file over pasting it.
- The private identity starts with `AGE-SECRET-KEY-PQ-1...`; keep `pq-key.privkey` private and never send it.
- If `-pq` is rejected, check `age-keygen --help` and `age --version`.

</details>

#### Quantum-safe encrypt

<details>
<summary>Show Quantum-safe encrypt</summary>

```bash
age -R pq-key.pubkey -o ./file.age ./file
```

- Do not mix post-quantum and classic recipients in one file.

</details>

#### Quantum-safe decrypt

<details>
<summary>Show Quantum-safe decrypt</summary>

```bash
age -d -i pq-key.privkey -o ./file ./file.age
```

</details>

</details>

</details>

## Notes & info

<details>
<summary>Show Notes & info</summary>

### Security and usage notes

- **Protect your private key.** Anyone who obtains it may be able to decrypt files encrypted for that key. Keep it secret and maintain a secure backup.
- **Do not lose your private key or passphrase.** Data encrypted only for that key or passphrase cannot be recovered without it.
- **Keep secrets out of command arguments.** Use interactive passphrase entry rather than putting secrets in shell history or ordinary process listings.
- **File extensions are conventions.** `.age` is the conventional suffix; the suffix itself does not determine or validate the file contents.
- **Use a separate integration guide for pipelines.** For TAR + MozLZ4 compression followed by age encryption, see the [TAR + MozLZ4 + age integration guide](../../integrations/age-mozlz4/README.md).

### Quick CLI reference

### General syntax

```bash
age [flags] [input]
age-keygen [flags]
```

`age` reads from the named input file, or from standard input when no input file is supplied. Use `-o` to select an output file; otherwise, output is written to standard output.

#### Key management

| Command / argument | Meaning |
|---|---|
| `age-keygen -o FILE` | Generate a private identity (key) file. |
| `age-keygen -y FILE` | Derive and print the public key matching a private identity. |
| `age-keygen -y FILE -o OUTPUT` | Save the matching public key to a file. |

#### Encryption

| Argument | Meaning |
|---|---|
| `-r age1...` | Encrypt to a public key pasted directly in the command; repeat `-r` for multiple recipients. |
| `-R key.pubkey` | Encrypt to public key(s) read from a file, one recipient per line; `#` lines are comments. Better for saved/multiple recipients and quantum-safe `age1pq1...` keys. |
| `-p` | Encrypt using an interactively entered passphrase. |
| `-o FILE` | Write the encrypted output to a file. |

Examples:

```bash
age -R ./.agepubkey -o ./file.ext.age ./file.ext
age -p -o ./file.ext.age ./file.ext
```

#### Decryption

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


</details>
