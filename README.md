# MozLZ4, age, and Other Ciphers & Archive Formats

A collection of practical documentation, command-line examples, and workflows for file encryption, compression, and archive formats.

## Documentation

### Compression and archive formats

- [Mozilla LZ4 (MozLZ4)](docs/mozlz4/README.md) — MozLZ4 format overview, compression/decompression, TAR workflows, and platform-specific command examples.
- [Obscure compression formats](docs/compression-formats/README.md) — an index of less-common compression formats, their algorithms, and associated tools.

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
│   ├── compression-formats/
│   │   ├── README.md
│   │   ├── aplib/
│   │   ├── fastlz/
│   │   ├── iwa/
│   │   ├── lz11/
│   │   ├── mio0/
│   │   ├── prs/
│   │   ├── snappy/
│   │   └── yaz0/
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

This repository is intended as a growing reference for compression formats, encryption tools, and archive workflows.

## Contributions

Corrections, clarifications, and additional tested examples are welcome. When contributing command examples, document relevant tool requirements and compatibility assumptions.
