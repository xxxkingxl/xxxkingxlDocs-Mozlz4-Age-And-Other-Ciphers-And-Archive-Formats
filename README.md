# MozLZ4, age, and Other Ciphers & Archive Formats

A collection of practical documentation, command-line examples, and workflows for file encryption, compression, and archive formats.

## Documentation

### Compression and archive formats

- [Mozilla LZ4 (MozLZ4)](docs/mozlz4/README.md) — MozLZ4 format overview, compression/decompression, TAR workflows, and platform-specific command examples.

### Encryption

- [age file encryption](docs/age/README.md) — key generation, public-key and passphrase encryption, decryption, and CLI reference.

### Integrations

- [TAR + MozLZ4 + age](docs/integrations/age-mozlz4/README.md) — a streaming workflow combining TAR archiving, MozLZ4 compression, and age encryption.

## Repository layout

```text
.
├── README.md
├── docs/
│   ├── age/
│   │   └── README.md
│   ├── integrations/
│   │   └── age-mozlz4/
│   │       └── README.md
│   └── mozlz4/
│       └── README.md
└── assets/
    ├── img/            # images and diagrams
    └── aux/            # auxiliary assets and supporting files
```

- `docs/` contains the written guides.
- `assets/` contains repository assets.
- `assets/img/` is for images and diagrams.
- `assets/aux/` is for auxiliary assets and supporting files.

## Scope

This repository is intended as a growing reference. More guides for other ciphers and archive formats can be added as they are documented.

## Contributions

Corrections, clarifications, and additional tested examples are welcome. When contributing command examples, document relevant tool requirements and compatibility assumptions.
