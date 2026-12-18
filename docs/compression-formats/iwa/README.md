# Apple IWA

Initial reference for Apple's iWork IWA data framing.

## Overview

- **Extension:** `.iwa`.
- **Compression type:** Apple iWork Snappy framing.
- **Tool / implementation:** [snzip](https://github.com/kubo/snzip) is listed as the associated CLI tool in the initial format inventory.

## To document

- IWA container / record structure and where Snappy compression is used.
- What snzip can and cannot decode from IWA data.
- Extraction and inspection workflow.
- Build requirements, examples, and compatibility.
- Test samples and known limitations.

## Note

IWA is an iWork-specific framing/container context, not simply another name for a generic `.sz` Snappy file. The exact relationship and tool support should be verified before documenting commands.
