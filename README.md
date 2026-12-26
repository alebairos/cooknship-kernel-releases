# cooknship-kernel releases

Binaries of **cooknship-kernel**, the optimistic, BIP-340-signed, zero-ceremony delivery kernel for software agents. The ledger lives in `refs/cooknship/ledger` (no server, zero tracked repo files); the binary is named `cooknship-kernel` so it installs cleanly alongside `cooknship` (`cooknship-machine`).

This repo holds releases only, not the source. The release workflow of `alebairos/cooknship-kernel` writes this README (from `release/README.md` and `release/quickstart.md`) at each release; edits here are overwritten.

<!-- quickstart: generated from release/quickstart.md; do not edit here -->
## Quick start

In a clone of any git repository (installs `cooknship-kernel` into `~/.local/bin` — separate from `cooknship` so both coexist with zero conflicts):

```bash
curl -fsSL https://github.com/alebairos/cooknship-kernel-releases/releases/download/v0.1.0-rc.1/install.sh | sh
cooknship-kernel --version
cooknship-kernel init --test-fast '<fast test command>' --test-full '<full test command>'
cooknship-kernel next
```

- **Zero repo files written:** `init` creates `refs/cooknship/ledger` and local `.git/cooknship/` keys/config; your working tree stays 100% clean.
- **Minimal remote refs (`1 + R`):** only `refs/cooknship/ledger` and one `refs/cooknship/lease/<repo>` per product repo (`0` `refs/runs/*` ref sprawl).
- **Optimistic fast lane & per-repo lease:** disjoint WIs land in parallel via `git merge-tree` conflict skip and fast/full lane scheduling; `cooknship-kernel land --watch` renews its per-repo TTL CAS lease.
- **BIP-340 signed facts & risk preservation:** machine facts carry Schnorr signatures verified by `cooknship-kernel verify --full`; clean rebases preserve human risk approvals via `cleared_risk_hash`.
- **Multi-repo:** pass `--host <ledger-repo> --repo <name>=<path>` to coordinate multiple repos under one ledger while running independent per-repo land leases.
- **Platforms:** Linux `x86_64` (static musl) and macOS (`arm64` + `x86_64`). Windows (`x86_64-pc-windows-msvc` + `install.ps1`) is planned next.
<!-- quickstart end -->

## Install

```bash
curl -fsSL https://github.com/alebairos/cooknship-kernel-releases/releases/latest/download/install.sh | sh
cooknship-kernel --version
```

*(For prereleases such as `v0.1.0-rc.1`, replace `latest/download` with `download/v0.1.0-rc.1`.)*

`install.sh` carries the sha256 of each archive of its release and refuses anything that does not match. It installs `cooknship-kernel` into `~/.local/bin` (set `COOKNSHIP_KERNEL_BIN` to change it). Builds: Linux `x86_64` (static musl), macOS `arm64`, macOS `x86_64`. Windows planned next.
