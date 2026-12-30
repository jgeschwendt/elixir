# elixir

Mix-package monorepo for jlg's Elixir configs: `jlg_credo`, the canonical Credo config as a Credo plugin, consumed as a sparse git dependency. The packages are the product.

## Invariants

- Credo is pinned exactly, so a release that ships a check `credo.exs` does not name fails the inventory test instead of drifting in.
- The plugin registers `credo.exs` as Credo's default config, so every project's `.credo.exs` merges over it.
- Strict rides in the base config, so `mix credo` runs every check strict.
- The base turns off only the checks in `disabled`, each with the fact that decides it.
