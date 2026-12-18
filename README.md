# MozLZ4, age, and Other Ciphers & Archive Formats

A collection of practical documentation, command-line examples, and workflows for file encryption, compression, and archive formats.

## Documentation

### Compression

- [Compression formats](docs/compression-formats/README.md) — an index of general-purpose, application-specific, and platform-specific compression formats, their algorithms, and associated tools.
- [Mozilla LZ4 (MozLZ4)](docs/compression-formats/mozlz4/README.md) — MozLZ4 format overview, compression/decompression, TAR workflows, and platform-specific command examples.

### Encryption / Ciphers

- [Encryption and ciphers](docs/encryption/README.md) — index of encryption tools and cryptographic formats.
- [age file encryption](docs/encryption/age/README.md) — key generation, public-key and passphrase encryption, decryption, and CLI reference.

### Integrations

- [TAR + MozLZ4 + age](docs/integrations/age-mozlz4/README.md) — a streaming workflow combining TAR archiving, MozLZ4 compression, and age encryption.

## Repository layout

```text
.
├── README.md
├── docs/
│   ├── compression-formats/
│   │   ├── README.md
│   │   ├── aplib/
│   │   ├── fastlz/
│   │   ├── iwa/
│   │   ├── lz11/
│   │   ├── mio0/
│   │   ├── mozlz4/
│   │   ├── prs/
│   │   ├── snappy/
│   │   └── yaz0/
│   ├── encryption/
│   │   ├── README.md
│   │   └── age/
│   └── integrations/
│       └── age-mozlz4/
│           └── README.md
└── assets/
    ├── img/            # images and diagrams
    └── aux/            # auxiliary assets and supporting files
```

- `docs/` contains the written guides.
- `assets/` contains repository assets.
- `assets/img/` is for images and diagrams.
- `assets/aux/` is for auxiliary assets and supporting files.

## Scope

This repository is intended as a growing reference for compression formats, encryption tools, and archive workflows.

## Contributions

Corrections, clarifications, and additional tested examples are welcome. When contributing command examples, document relevant tool requirements and compatibility assumptions.
