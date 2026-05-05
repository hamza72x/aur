# AUR Packages

## warp-cli

Cloudflare WARP client for Arch Linux.

### Install

```bash
git clone https://github.com/hamza72x/aur.git
cd aur/warp-cli
makepkg -si
```

### Enable the service

```bash
sudo systemctl enable --now warp-svc
warp-cli registration new
warp-cli connect
```

## slack-desktop

Slack Desktop for Linux.

### Install

```bash
git clone https://github.com/hamza72x/aur.git
cd aur/slack-desktop
makepkg -si
```
