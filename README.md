<div align="center">

<img src="snap/gui/blackbird.png" alt="Blackbird logo" width="128" />

# Blackbird

**Find public accounts by username or email**

[![blackbird](https://snapcraft.io/blackbird/badge.svg)](https://snapcraft.io/blackbird)
[![Base: core24](https://img.shields.io/badge/Base-core24-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core24)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Blackbird](https://github.com/antoniaci/blackbird), a tool for finding public accounts by username or email.

</div>

---

## Getting Started

<a href="https://snapcraft.io/blackbird"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install blackbird --edge
blackbird --help
```

## Configure

Reports are saved under `~/snap/blackbird/common/results`. Pass username and
email list files from non-hidden paths in your home directory. Optional
environment settings go in `~/snap/blackbird/common/.env`.

## Limitations

- The first username search downloads the WhatsMyName catalog. Use
  `--no-update` once a local copy has been downloaded.
- The snap follows development snapshots because upstream has no tagged releases.

## Build

```bash
git clone https://github.com/sidalit/blackbird-snap.git
cd blackbird-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/blackbird-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/antoniaci/blackbird/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/blackbird-snap/blob/main/LICENSE).
