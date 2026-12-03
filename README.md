# vxchat releases

Release artifacts and the version manifest for vxchat self-update. The authoritative deployment endpoint remains `https://api.httn.org/vxchat/`; this repository exists so clients can check and download updates without VPN.

- `versions.txt` — the current stable version, one line. Clients read this file to decide whether an update is available.
- `version.txt` — legacy alias with the same content, kept for older tooling.
- `vxchat.sha256` — checksums for all published artifacts.
- `cert.pem` / `root.fingerprint.txt` — TLS certificate and DER SHA-256 pin used by `install.sh`.
- GitHub Releases — client binaries (`vxchat-client-linux-x86_64`, `vxchat-client-windows-x86_64.exe`), server binary, installer.

Verify with `sha256sum -c vxchat.sha256` after downloading.

## One-command client install / update

On Linux or Git Bash for Windows:

```sh
curl -fsSL https://raw.githubusercontent.com/Vxlomshikpro/vxchat-releases/main/install.sh | bash
```

The installer reads `versions.txt`, downloads the matching client from GitHub Releases, verifies its SHA-256 against `vxchat.sha256`, verifies the TLS certificate pin, installs the binary to `~/.local/bin/vxchat` (or `vxchat.exe` on Windows), and leaves any extra rotation pins/validity window in `tls-pins.toml` intact. Restart the client afterwards; future self-updates come from this repository.

Set `VXCHAT_BIN_DIR` to install somewhere other than `~/.local/bin`.
