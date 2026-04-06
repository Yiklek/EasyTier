# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

EasyTier is a decentralized, full-mesh P2P VPN solution built with Rust and Tokio. It enables secure network connections between devices with minimal configuration, supporting NAT traversal, multiple protocols, and cross-platform deployment.

## Common Commands

### Building
```bash
# Core binary
cargo build --release

# Cross-platform builds
cargo build --release --target x86_64-unknown-linux-musl     # Linux x86_64
cargo build --release --target aarch64-unknown-linux-musl    # Linux ARM64
cargo build --release --target x86_64-apple-darwin           # macOS x86_64
cargo build --release --target aarch64-apple-darwin          # macOS M1/M2
cargo build --release --target x86_64-pc-windows-msvc        # Windows x86_64
```

### Testing
```bash
# Linux system configuration required before testing
sudo modprobe br_netfilter
sudo sysctl net.bridge.bridge-nf-call-iptables=0
sudo sysctl net.bridge.bridge-nf-call-ip6tables=0

# Run tests
cargo test --no-default-features --features=full --verbose
```

### Running
```bash
# easytier-core (main VPN daemon)
sudo easytier-core -d --network-name <name> --network-secret <secret> -p tcp://<peer-ip>:11010

# easytier-cli (management CLI)
easytier-cli peer     # View connected peers
easytier-cli route    # View routing information
easytier-cli node     # View local node information
```

### Development
```bash
# Install dependencies
pnpm -r install

# GUI build
pnpm -r build
cd easytier-gui && pnpm tauri build

# Generate shell completions
easytier-core --gen-autocomplete fish > ~/.config/fish/completions/easytier-core.fish
```

## Architecture

### Workspace Structure
```
easytier/          # Core VPN library and binaries
easytier-gui/      # Tauri desktop GUI application
easytier-web/      # Web dashboard and frontend
easytier-rpc-build # Protobuf RPC code generation
easytier-contrib/  # FFI, Android JNI, and other tools
```

### Core Modules (`easytier/src/`)
- **core.rs** - Main VPN core implementation (46K lines)
- **instance/** - VPN instance management, TUN device, DNS server
- **launcher.rs** - Process launcher and configuration
- **peers/** - Peer connection management, encryption, peer RPC
- **connector/** - Network connectors including UDP hole punching for NAT traversal
- **tunnel/** - Multiple tunnel protocols (UDP, TCP, WebSocket, WireGuard, QUIC, KCP, FakeTCP)
- **proto/** - Protocol definitions and RPC types
- **gateway/** - SOCKS5 proxy and tokio-smoltcp gateway
- **rpc_service/** - RPC service implementation using tonic/Protobuf
- **vpn_portal/** - WireGuard VPN portal for external clients
- **web_client/** - HTTP client for web API communication
- **peer_center/** - Peer discovery and coordination

### Key Technical Details

**RPC System:**
- Uses Protobuf with tonic-build for code generation
- RPC definitions in `easytier-rpc-build/`
- Both internal (peer-to-peer) and external (management) RPC APIs

**Network Protocols:**
- UDP hole punching for NAT traversal
- Support for FullCone, Symmetric, and other NAT types
- Multiple transport protocols with automatic fallback

**Encryption:**
- WireGuard (via boringtun)
- AES-GCM
- Snow protocol
- ring for cryptographic operations

**Performance:**
- Zero-copy packet handling with `zerocopy`
- async/await throughout with Tokio
- smoltcp for embedded TCP/UDP handling
- Optional Jemalloc for memory optimization

**Features (Cargo.toml):**
- `default`: wireguard, websocket, smoltcp, tun, socks5, kcp, quic, faketcp, magic-dns, zstd
- `full`: default + aes-gcm, openssl-crypto

## Requirements

- Rust 1.93
- Node.js v21+ and pnpm v9+ (for GUI/web)
- LLVM/Clang and Protoc
- Platform-specific build dependencies (see CONTRIBUTING.md)
