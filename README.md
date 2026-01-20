# Aegis 🛡️

**Privacy-Preserving, End-to-End Encrypted Messaging over Tor**

[![License:  MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.75%2B-orange.svg)](https://www.rust-lang.org/)

## Overview

Aegis is a secure, metadata-resistant messaging system designed for closed, invitation-only group communication. It operates exclusively over the Tor network using onion services, ensuring complete IP address anonymity.

### Key Features

- **🔐 End-to-End Encryption**: X25519 key exchange, ChaCha20-Poly1305 AEAD, Signal Double Ratchet
- **🧅 Tor-Only Transport**: All communication via Tor v3 onion services
- **🚫 No Accounts**: Cryptographic identities only, no usernames or phone numbers
- **🔒 Closed Groups**: Invitation-only cells with operational codenames
- **🛡️ Metadata Protection**: Fixed-size padded frames, traffic analysis resistance
- **⚡ Untrusted Server**: Zero plaintext storage, cryptographic admission control
- **🤖 Local ML**: Client-side anomaly detection and traffic smoothing

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Aegis System                         │
├─────────────────────────────────────────────────────────┤
│  Client (Rust)          Server (Rust)                   │
│  ├─ Identity Mgmt       ├─ Message Queue                │
│  ├─ Crypto (E2EE)       ├─ Proof-of-Work                │
│  ├─ Tor Client          ├─ Rate Limiting                │
│  ├─ Group Mgmt          ├─ Admission Control            │
│  └─ Local ML            └─ Tor Hidden Service           │
└─────────────────────────────────────────────────────────┘
                      │
                      ▼
              Tor Network (v3 Onion Services)
```

## Quick Start

### Prerequisites

- **Rust**:  1.75 or later
- **Tor**: 0.4. 7 or later
- **OS**: Linux, macOS, or Windows

### Installation

```bash
# Clone repository
git clone https://github.com/Kritarth123-prince/Aegis.git
cd Aegis

# Build all components
cargo build --release --workspace

# Run server
cargo run --bin aegis-server --release

# Run client (in another terminal)
cargo run --bin aegis-client --release
```

## Development

### Project Structure

```
Aegis/
├── server/       # Untrusted relay server
├── client/       # End-user client application
├── shared/       # Shared cryptographic protocols
├── cli/          # Command-line interface tools
├── docs/         # Documentation
└── tests/        # Integration tests
```

### Build Commands

```bash
# Build everything
make build

# Run tests
make test

# Check code formatting
make fmt

# Run linter
make lint

# Clean build artifacts
make clean
```

## Security

### Threat Model

**Protected Against:**
- Network surveillance (Tor)
- Server compromise (E2EE)
- Traffic analysis (padding, cover traffic)
- Metadata leakage (blinded IDs)

**Not Protected Against:**
- Endpoint compromise
- Physical device seizure
- Global passive adversary

### Cryptographic Primitives

- **Identity**:  Ed25519
- **Key Exchange**: X25519
- **Encryption**: ChaCha20-Poly1305
- **Hashing**:  BLAKE2b/BLAKE3
- **KDF**: HKDF-SHA256
- **Ratcheting**: Signal Double Ratchet

## Contributing

We welcome contributions!  Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Development Setup

```bash
# Install development dependencies
rustup component add rustfmt clippy

# Run all checks before committing
cargo check-all
cargo test-all
cargo clippy-all
cargo fmt-all
```

## Authors

- **Kritarth Ranjan** - [@Kritarth123-prince](https://github.com/Kritarth123-prince)
- **Manish Nailwan** - [@Manish-Nailwal](https://github.com/Manish-Nailwal)

## License

This project is dual-licensed under: 
- MIT License ([LICENSE-MIT](LICENSE-MIT))
- Apache License 2.0 ([LICENSE-APACHE](LICENSE-APACHE))

## Disclaimer

⚠️ **This is research software.  It has not been independently audited.  Use at your own risk.**

## Acknowledgments

- Signal Protocol for Double Ratchet design
- Tor Project for anonymity infrastructure
- libsodium for cryptographic primitives

---

**Built with 🦀 Rust**