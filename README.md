# cooknship-kernel releases

Binaries of **cooknship-kernel**, the optimistic, BIP-340-signed, zero-ceremony delivery kernel for software agents. The ledger lives in `refs/cooknship/ledger` (no server, zero tracked repo files); the binary is named `cooknship-kernel` so it installs cleanly alongside `cooknship` (`cooknship-machine`).

This repo holds releases only, not the source. The release workflow of `alebairos/cooknship-kernel` writes this README (from `release/README.md` and `release/quickstart.md`) at each release; edits here are overwritten.

<!-- quickstart: generated from release/quickstart.md; do not edit here -->
## Quick start

In a clone of any git repository (installs `cooknship-kernel` into `~/.local/bin` — separate from `cooknship` so both coexist with zero conflicts):

```bash
curl -fsSL https://github.com/alebairos/cooknship-kernel-releases/releases/download/v0.1.0/install.sh | sh
cooknship-kernel --version
cooknship-kernel init --remote origin --test-fast '<fast test>' --test-full '<full test>'
cooknship-kernel next
```

For multi-repo hosts (e.g. `engine` + `app` with different test suites):

```bash
cooknship-kernel init --host <host-dir> --remote origin \
  --repo engine=./engine --repo app=./app \
  --test-for engine='cargo test' --test-for app='flutter test'
```

- **Start agents with one sentence:** *"Run `cooknship-kernel next --as <role>` and follow it; never run human (`relay`) commands yourself."* Use `cooknship-kernel guide` or `<cmd> --help` anytime (0 repo files written).
- **Real checks & fail-closed CLI:** `intent --check <script-path|blob>` auto-hashes a check script into Git; `certify` runs `base_check`, `attest` runs repo tests + overlaid checks in `bwrap`, `land` keeps your checkout clean and pushes the landed branch, `record-checks` runs checks against the landed tip, and every refusal/unknown flag exits `1` with a recovery hint.
- **Parallel stigmergy & multi-machine sessions:** Local `git worktree` slots share `.git/cooknship/` automatically; remote VMs run `cooknship-kernel join --remote origin` + `keygen --out <key>`, get enrolled via `cooknship-kernel enroll --session <id> --pubkey <pub> --as <master>`, and sign with `--as <id> --key-file <key>` (zero master keys copied). Worker `next --as <actor>` auto-claims ephemeral TTL pheromones on `refs/cooknship/claims/<repo>` (`--peek` for read-only).
- **Human authority separation:** Keys are mode `0600`; the human key lives outside the repo (`~/.config/cooknship-kernel/`, or `--human-key` / `--human-signer <cmd>`), and human gates (`spec-accept`, `approve`, `verdict`) require explicit `--as human`.
- **Platforms:** Linux `x86_64` (static musl) and macOS (`arm64` + `x86_64`). Windows (`x86_64-pc-windows-msvc` + `install.ps1`) is planned next.
<!-- quickstart end -->

## Install

```bash
curl -fsSL https://github.com/alebairos/cooknship-kernel-releases/releases/latest/download/install.sh | sh
cooknship-kernel --version
```

`install.sh` carries the sha256 of each archive of its release and refuses anything that does not match. It installs `cooknship-kernel` into `~/.local/bin` (set `COOKNSHIP_KERNEL_BIN` to change it). Builds: Linux `x86_64` (static musl), macOS `arm64`, macOS `x86_64`. Windows (`x86_64-pc-windows-msvc` + `install.ps1`) planned next.
