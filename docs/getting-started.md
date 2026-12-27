# Getting started with Polaris-Configuration

## Prerequisites

`make` and Docker usable without sudo (`make setup` prepares the host).

## Build

```bash
make setup
make build
```

## Run

```bash
make run        # https://localhost:8443, state in ./data
make run-mock   # fake sysroot, no hardware
```

## Test

```bash
make test
make test-sanitize
make lint
```

## Troubleshooting

No known issues recorded.
