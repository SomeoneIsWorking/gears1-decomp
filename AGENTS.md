# AGENTS.md

Facts about this repository; the working rules are the global instructions and the skills.

- Split and check: `python3 <re-harness>/tools/xex_split.py . <default.xex> --jeff <jeff>` (README). Run it in every
  change to `config/`. A function without a `.pdata` entry needs its `size:` in the symbol map, or jeff stops and names it.
- The maps are also checked by [symbol-constants](https://github.com/SomeoneIsWorking/symbol-constants), which makes the
  port's constants: `python3 symbol_constants.py --images config/images.toml --namespace gears1 --output <tmp dir>`.
- A new name goes into `config/symbols/gears1.txt` at its address, in address order, and a field into
  `config/layouts/gears1.txt`; the port bumps this submodule in the change that uses it.
- Progress: `python3 <re-harness>/tools/decomp_progress.py . --write` after a split.
- The frontier: `python3 <re-harness>/tools/re_frontier.py <cmd>` from this root.
- `orig/`, `asm/` and `build/` hold the game's code and never enter git.
- Leaked Unreal Engine 3 or Gears source is never consulted.
