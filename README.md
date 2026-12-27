# Polaris-Configuration

## Overview

Polaris-Configuration is an on-device web configuration service for Polaris embedded-Linux systems. A C++17 engine and the `webconfigd` daemon serve a vanilla JavaScript frontend over HTTPS, with state in SQLite.

## How it fits

![How Polaris-Configuration fits in](docs/diagrams/system.drawio.svg)

meta-polaris fetches and packages it into the device image. No runtime connection to another Polaris repository was confirmed.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
