## Setup

```sh
cargo install elf2uf2-rs --locked
cargo install
```

## Study Notes

### Setup From Scratch

```sh
rustup target add thumbv6m-none-eabi
cargo new rp-pico
cargo install elf2uf2-rs --locked
cargo add cortex_m cortex_m_rt embedded-hal panic-halt rp2040-boot2 rp2040_hal
```

### Configure Workspaces

> [!Tip]
> https://github.com/pksunkara/cargo-workspaces

```toml
[workspace]
resolver = "2"
members = [
  "apps/*"
]

[workspace.package]
version = "0.1.0"
edition = "2021"
authors = ["lihsai0"]

[workspace.dependencies]
```
