# Ech0-Next Releases

Public downloads, container references and release metadata for **Ech0-Next**.

This repository intentionally contains **no source code**. Source is private; all
user-facing release artifacts are public.

- **Server downloads:** see [Releases](https://github.com/useEch0/Ech0-Next-Releases/releases)
- **Server self-update index:** `https://github.com/useEch0/Ech0-Next-Releases/releases/latest/download/latest.json`
- **Container images:** `ghcr.io/useech0/ech0-next` (primary) and `sn0wl1n/ech0-next` (Docker Hub mirror)
- **Helm chart repository:** `https://useech0.github.io/Ech0-Next-Releases` (`helm repo add ech0 ...`)
- **CLI:** `npm install -g @useech0/cli`
- **Website / documentation / licensing:** <https://ech0.app/> and <https://ech0.app/docs>

## Verify downloads

Each server release includes `checksums.txt`. Verify archives before install:

```sh
sha256sum -c checksums.txt
```

Self-update archives also contain a signed `manifest.json` verified by the
embedded Ech0 release public key.

## Support

- Documentation: <https://ech0.app/docs>
- Support: <mailto:support@ech0.app>
