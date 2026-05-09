# gr-releases

Pre-built binaries for the [`gr`](https://github.com/Immy6315/GR) multi-agent
PR reviewer.

This repo intentionally contains **no source code** — only release
artifacts. The source is invitation-only at `Immy6315/GR`.

## Install

The recommended path is via the Claude Code plugin:

```
/plugin marketplace add Immy6315/claude-marketplace
/plugin install gr-reviewer@immy6315-marketplace
```

…then run the bootstrap when prompted. It downloads the right
binary from the [Releases](https://github.com/Immy6315/gr-releases/releases)
tab on this repo for your OS and architecture.

## Manual download

```bash
# macOS Apple Silicon
curl -fsSL https://github.com/Immy6315/gr-releases/releases/latest/download/gr-darwin-arm64 -o /usr/local/bin/gr
chmod +x /usr/local/bin/gr

# macOS Intel
curl -fsSL https://github.com/Immy6315/gr-releases/releases/latest/download/gr-darwin-amd64 -o /usr/local/bin/gr

# Linux x86_64
curl -fsSL https://github.com/Immy6315/gr-releases/releases/latest/download/gr-linux-amd64 -o /usr/local/bin/gr

# Linux ARM64
curl -fsSL https://github.com/Immy6315/gr-releases/releases/latest/download/gr-linux-arm64 -o /usr/local/bin/gr
```

## Verify

```bash
gr version
gr --help
```

## Uninstall

```bash
gr uninstall --purge
```

## Issues / support

Open issues against the source repo (you'll need an invite):
https://github.com/Immy6315/GR/issues

## License

Internal — distribution by invitation.
