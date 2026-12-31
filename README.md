# cooknship-kernel releases

Binaries of **cooknship-kernel**, the optimistic, BIP-340-signed, zero-ceremony delivery kernel for software agents. The ledger lives in `refs/cooknship/ledger` (no server, zero tracked repo files); the binary is named `cooknship-kernel` so it installs cleanly alongside `cooknship` (`cooknship-machine`).

This repo holds releases only, not the source. The release workflow of `alebairos/cooknship-kernel` writes this README (from `release/README.md` and `release/quickstart.md`) at each release; edits here are overwritten.

<!-- quickstart: generated from release/quickstart.md; do not edit here -->
## Quick start

In a clone of any git repository (installs `cooknship-kernel` into `~/.local/bin` — separate from `cooknship` so both coexist with zero conflicts):

```bash
curl -fsSL https://github.com/alebairos/cooknship-kernel-releases/releases/download/v0.2.13/install.sh | sh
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
- **Real checks & fail-closed CLI:** `intent --check <script-path|blob>` embeds certified check blobs directly inside `refs/cooknship/ledger` (travels automatically to joined clones); `certify` runs `base_check`, `attest` runs repo tests + overlaid checks in `bwrap`, `land` signs the `Land` your executor measured and appends it to the ledger by compare-and-swap on its tip (stacking and testing trees, moving and pushing branches, and PR workflows are your harness's; gate CI with `cooknship-kernel verify --full`), and every refusal/bad key exits `1` before appending to the ledger.
- **Zero-copy multi-clone & stigmergy:** Local `git worktree` slots share `.git/cooknship/` automatically. Remote clones run `cooknship-kernel join --remote origin --test-fast '<fast test>'` (auto-binds the canonical genesis repo name) + `keygen --out <key>`, enroll workers via `enroll --session <id> --pubkey <pub> --as <master>`, and register remote runner hosts via `add-machine --machine <id> --pubkey <pub> --as human` + `join --remote origin --test-fast '<fast test>' --machine <id> --machine-key <key>` on the runner — zero private keys copied across machines.
- **Human authority separation:** Keys are mode `0600` (and `keygen`/`enroll --key-out` refuse to overwrite); the human key lives outside the repo (`~/.config/cooknship-kernel/`, `--human-key`, or external `--human-signer <cmd>` signing 64-hex BIP-340 digests on stdin), and human gates (`spec-accept`, `approve`, `verdict`, `add-machine`, `remove-machine`) require explicit `--as human`.
- **Platforms:** Linux `x86_64` (static musl) and macOS (`arm64` + `x86_64`). Windows (`x86_64-pc-windows-msvc` + `install.ps1`) is planned next.
<!-- quickstart end -->

## Install

```bash
curl -fsSL https://github.com/alebairos/cooknship-kernel-releases/releases/latest/download/install.sh | sh
cooknship-kernel --version
```

`install.sh` carries the sha256 of each archive of its release and refuses anything that does not match. It installs `cooknship-kernel` into `~/.local/bin` (set `COOKNSHIP_KERNEL_BIN` to change it). Builds: Linux `x86_64` (static musl), macOS `arm64`, macOS `x86_64`. Windows (`x86_64-pc-windows-msvc` + `install.ps1`) planned next.
