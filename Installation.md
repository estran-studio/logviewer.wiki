# Installation

LogViewer can be installed on macOS, Linux, and Windows through various methods.

## Homebrew (macOS & Linux)

The recommended installation method for macOS and Linux:

```bash
brew tap estran-studio/tap
brew install logviewer
```

## Scoop (Windows)

For Windows users:

```powershell
scoop bucket add estran-studio https://github.com/estran-studio/scoop-bucket
scoop install logviewer
```

## AUR (Arch Linux)

Available on the Arch User Repository:

[logviewer-bin](https://aur.archlinux.org/packages/logviewer-bin)

```bash
# Using yay
yay -S logviewer-bin

# Using paru
paru -S logviewer-bin
```

## Quick Install Script (Linux & macOS)

Download the latest release and install to `/usr/local/bin`:

```bash
curl -L "https://github.com/estran-studio/logviewer/releases/latest/download/logviewer-$(uname -s | tr '[:upper:]' '[:lower:]')-$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')" -o ./logviewer && chmod +x ./logviewer
sudo mv ./logviewer /usr/local/bin/
```

## Docker

Run LogViewer without installing it on your host system. Add this function to your shell configuration (`.zshrc` or `.bashrc`):

```bash
# Add to ~/.zshrc or ~/.bashrc
logviewer() {
   docker run -it --rm \
     -v $HOME/.logviewer/config.yaml:/config.yaml \
     -v $HOME/.ssh:/.ssh \
     -v /var/run/docker.sock:/var/run/docker.sock \
     ghcr.io/estran-studio/logviewer:latest "$@"
}
```

This mounts your config file, SSH keys (for SSH backend), and Docker socket (for Docker backend).

## Build from Source

Requires Go 1.27 or later:

```bash
git clone https://github.com/estran-studio/logviewer.git
cd logviewer
make build
make install PREFIX=$HOME/.local/bin
```

Or install directly with Go:

```bash
go install github.com/estran-studio/logviewer@latest
```

## Verify Installation

After installation, verify it works:

```bash
logviewer version
```

## Next Steps

1. Run the interactive configuration wizard: `logviewer configure`
2. See [[CLI-Usage]] for basic usage
3. See [[Configuration]] for manual config file setup
