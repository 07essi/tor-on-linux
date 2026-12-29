# tor-on-linux

Notes for installing and using Tor on Linux with `sudo`.

## Install

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install tor torsocks
```

### Arch Linux

```bash
sudo pacman -S tor torsocks
```

### Fedora

```bash
sudo dnf install tor torsocks
```

## Start Tor

On systemd systems:

```bash
sudo systemctl enable --now tor
systemctl status tor
```

## Check that Tor is working

Tor listens as a SOCKS5 proxy on `127.0.0.1:9050` by default. Check your public IP through Tor:

```bash
torsocks curl https://check.torproject.org/api/ip
```

The response should report `"IsTor": true`.

## Route a command through Tor

```bash
torsocks curl https://example.com
```

You can also point applications that support a SOCKS5 proxy at `127.0.0.1:9050`.

## Notes

- For browsing, prefer [Tor Browser](https://www.torproject.org/download/) over routing a regular browser through Tor.
- Tor does not make unsafe behavior safe: avoid logging into personal accounts when you need anonymity, and do not open downloaded files while online if they could deanonymize you.
- Only use `sudo` for installing packages and managing the service; run your own commands as your normal user.
