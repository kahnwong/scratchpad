# scratchpad

Scratchpad for when you need to edit/note snippets.

## Features

- Syntax highlighting (JSON, YAML, TOML, Bash, Go, JavaScript, Rust, Python)
- Convert between JSON / YAML / TOML

## Install

See [releases](https://github.com/kahnwong/scratchpad/releases).

## Development

### Pre-reqs

```bash
sudo apt install -y \
    flatpak-builder \
    meson \
    ninja-build \
    libgtk-4-dev \
    libadwaita-1-dev \
    libgtksourceview-5-dev

flatpak install flathub org.gnome.Platform//50 org.gnome.Sdk//50 -y
```

### Run Locally

```bash
cargo run
```

### Remove Outdated SDKs

```bash
# Unpin outdated SDKs
flatpak pin --system --remove runtime/org.gnome.Sdk/x86_64/48
flatpak pin --system --remove runtime/org.freedesktop.Sdk.Extension.rust-stable/x86_64/24.08

# Remove outdated SDKs and runtimes
flatpak uninstall --system \
org.gnome.Sdk//48 \
org.freedesktop.Sdk.Extension.rust-stable//24.08 \
org.freedesktop.Platform.GL.default//24.08 \
org.freedesktop.Platform.GL.default//24.08extra

# Clean up and verify
flatpak uninstall --system --unused
flatpak upgrade
```

## Screenshots

![json](docs/json.webp)
![rust](docs/rust.webp)
