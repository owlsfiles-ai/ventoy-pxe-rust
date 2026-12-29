# ventoy-pxe-rust

PXE boot helpers: iPXE script, dnsmasq config, read-only TFTP (Rust) — rust edition.

> **Honest scope.** Upstream: ventoy/PXE is the open-source (iPXE) part of iVentoy; iVentoy itself is partly closed source.
> This is original clean-room code written for this repository. It does
> **not** provide iPXE firmware, a DHCP server, or iVentoy. Blood 0.0.26 std has no UDP sockets, so the Blood edition has no TFTP server. The TFTP round-trip test is `#[ignore]`d because UDP send was blocked in the build sandbox; run it with `cargo test -- --ignored` on a normal host before trusting TFTP on a LAN.

## What it does

It can generate a validated iPXE menu script and a dnsmasq PXE/TFTP configuration, validate MAC/IPv4 input, and (Rust only) serve boot files over read-only TFTP with path-traversal protection.

## Usage

```
ventoy-pxe-rust script <server-ipv4> <image>... | dnsmasq <server-ipv4> <tftp-root> [bootfile] | check-mac <mac> | tftp-serve <root> <bind-addr> [--once] (Rust only)
ventoy-pxe-rust --version
```

## Build and test

Rust, std-only, no dependencies.

```
cargo build --release && cargo test
```

## Licence

GPL-3.0-or-later. See `LICENSE`. Not affiliated with the Ventoy project;
file formats and command layouts follow public documentation.
AI-generated, human-reviewed.
