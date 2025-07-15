
This guide will walk you through installing Omarell on your Ubuntu system.

## Prerequisites

- **Operating System**: Ubuntu 24.04 LTS or newer
- **Desktop Environment**: GNOME (required for desktop features)
- **Internet Connection**: Stable connection for downloading packages

## Quick Installation

To install Omarell, simply run the following command in your terminal:

```bash
wget -qO- https://omakasui.lucapattocchio.dev/omarell | bash
```

For contributors and brave users who want to experiment with the latest features:

```bash
wget -qO- https://omakasui.lucapattocchio.dev/omarell-dev | bash
```

⚠️ **Warning**: The development version may contain unstable features and bugs.

## Troubleshooting

### Installation Failed

If installation fails, retry with:

```bash
source ~/.local/share/omarell/install.sh
```

### Permission Issues

Ensure you have sudo privileges:

```bash
sudo -v
```
