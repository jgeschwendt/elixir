# elixir

```stele
kind: system
purpose: Mix-package monorepo for jlg's Elixir configs — jlg_credo, the canonical Credo config as a Credo plugin, consumed as a sparse git dependency. The packages ARE the product.
commands:
  check: mise run check
  credo: mise x -C packages/credo -- mix credo --strict
  format-check: mise x -C packages/credo -- mix format --check-formatted
  test: mise x -C packages/credo -- mix test --cover
invariants:
  - claim: Credo is pinned exactly, so a release that ships a check credo.exs does not name fails the inventory test instead of drifting in
    anchor: ※ credo-pin
  - claim: the plugin registers credo.exs as Credo's default config, so every project's .credo.exs merges over it
    anchor: ※ credo-register
  - claim: strict rides in the base config, so `mix credo` runs every check strict
    anchor: ※ credo-strict
  - claim: the base turns off only the checks in `disabled`, each with the fact that decides it
    anchor: ※ credo-disabled
```

<!-- @stele -->

## Hazards (0 active)


## Map

| node           | kind      | purpose                                                                                                                                                          | unfold                                                             |
| -------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| packages/credo | container | credo.exs is the canonical config (every check on, reasoned `disabled`); lib/jlg/credo.ex compiles it in and registers it; test/ inventories and end-to-ends it. | `stele unfold packages/credo` · or read `packages/credo/AGENTS.md` |

## Indexes

All invariants: `.stele/index/invariants.md` · all hazards: `.stele/index/hazards.md`

## Engine

`stele` CLI available → `stele root | unfold <id> | invariants --touching <path> | hazards | nodes --kind <k>`. MCP: `stele serve`.
No engine → everything above is complete; nested AGENTS.md files carry the detail (nearest file wins).
<!-- @end -->
