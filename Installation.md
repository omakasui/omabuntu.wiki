
This guide will walk you through installing Omarell on your Ubuntu system.

## Prerequisites

- **Operating System**: Ubuntu 24.04 LTS or newer
- **Desktop Environment**: GNOME (required for desktop features)
- **Internet Connection**: Stable connection for downloading packages

## Quick Installation

To install Omarell, simply run the following command in your terminal:

```bash
eval "$(wget -qO- https://raw.githubusercontent.com/Kasui92/omarell/main/boot.sh)"
```

For contributors and brave users who want to experiment with the latest features:

```bash
OMARELL_REF=dev
eval "$(wget -qO- https://raw.githubusercontent.com/Kasui92/omarell/main/boot.sh)"
```

⚠️ **Warning**: The development version may contain unstable features and bugs.

## Troubleshooting

### Installation Failed

If installation fails, retry with:

```bash
source ~/.local/share/omakub/install.sh
```

### Permission Issues

Ensure you have sudo privileges:

```bash
sudo -v
```
