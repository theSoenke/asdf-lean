# asdf-lean

[asdf](https://asdf-vm.com/) plugin for [Lean 4](https://github.com/leanprover/lean4) (including `lean`, `lake`, `leanc`, etc.).

Only Lean 4 releases (and release candidates) are supported, on Linux and macOS (x86_64 and aarch64).

Requires `git`, `curl`, and either `zstd` (preferred, smaller download) or `unzip`.

## Install

```bash
asdf plugin add lean https://github.com/theSoenke/asdf-lean.git
asdf install lean 4.33.1
asdf set lean 4.33.1
```

## Legacy version file support

Supports reading `lean-toolchain` files (e.g. `leanprover/lean4:v4.33.1`) when `legacy_version_file = yes` is enabled in `~/.asdfrc`.
