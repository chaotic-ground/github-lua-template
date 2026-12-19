# github-lua-template

The starting point for small Lua libraries in chaotic-ground. Each library
does one thing, lives in its own repository named `lua-<feature>`, and stays
small enough to review in one sitting.

Use at your own risk.

## Rules for a library

- **One thing.** A few public functions, a few hundred lines with tests at
  most. When it grows past that, split it.
- **Pure Lua.** No C modules.
- **Runs everywhere as is.** Write only syntax and library calls that work on
  Lua 5.1, 5.2, 5.3, 5.4 and LuaJIT. That rules out `goto`, `//`, the bitwise
  operators, `<const>`, `<close>` and `_ENV`. CI runs the tests on every one of
  those versions.
- **Depend freely.** Use other small libraries, ours or anyone's, instead of
  copying code. Declare them in `lux.toml`.
- **English** for code, comments and docs.

## Starting a new library

1. Create the repository from this one and name it `lua-<feature>`.
2. In `lux.toml`, change `package`, `summary`, `homepage` and the source URL.
3. Rename `src/template.lua` and `spec/template_spec.lua`, then replace the
   example with your code and tests.
4. Rewrite this README: what the library does, a short example, and its API.

## Development

The project uses [Lux](https://lux.lumen-labs.org/).

```sh
lx test                      # run the tests on the default Lua
lx --lua-version 5.1 test    # or on a given version: 5.1, 5.2, 5.3, 5.4, jit
```

Code is formatted with [StyLua](https://github.com/JohnnyMorganz/StyLua) and linted with
[selene](https://github.com/Kampfkarren/selene) against the Lua 5.1 standard library. Run
`lefthook install` once after cloning to have both run on commit and the tests run on push.
Tool versions are pinned in `.tool-versions`, which updatecli keeps current. yamllint runs
through uv (`uv run --frozen --group lint yamllint --strict .`), pinned in `uv.lock`.

## Releases

Merging to `main` with [Conventional Commits](https://www.conventionalcommits.org/)
titles lets release-please open a release pull request that bumps the version
in `lux.toml`.
