# Invariants

| claim | node | anchor |
| --- | --- | --- |
| the base turns off only the checks in `disabled`, each with the fact that decides it | / | ※ credo-disabled |
| Credo is pinned exactly, so a release that ships a check credo.exs does not name fails the inventory test instead of drifting in | / | ※ credo-pin |
| the plugin registers credo.exs as Credo's default config, so every project's .credo.exs merges over it | / | ※ credo-register |
| strict rides in the base config, so `mix credo` runs every check strict | / | ※ credo-strict |
