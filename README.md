# mz_env

Environment variable access helpers for Mozhi — no dependencies. Typed
lookups (`get_int`, `get_bool`), defaults, required variables, bulk
snapshots, plus helpers that document the Mozhi filesystem sandbox and
the host platform. Built on the global `env()` builtin and the native
`fs` module.

Every function validates its arguments first and returns a structured
`{ok: false, error: "..."}` result for invalid input, so no call can
abort the interpreter. Predicate functions (`has`) return `false` for
invalid input.

## Install

```
mz i github:mozhi-cb/mz_env@v1.0.0
```

## Quick start

```
import mz_env

echo(mz_env.get("PATH"))                    // string, or null when unset
echo(mz_env.get_or("MISSING_VAR", "dflt"))  // "dflt"
echo(mz_env.require("HOME").value)          // {ok: false, ...} when unset
echo(mz_env.get_int("__PORT__").value)      // strict integer parsing
echo(mz_env.get_bool("__DEBUG__").value)    // 1/true/yes/on, 0/false/no/off
echo(mz_env.has("SHELL"))                   // true / false
echo(mz_env.snapshot(["HOME", "PATH"]))     // {"HOME": ..., "PATH": ...}
```

Run the bundled demo:

```
mozhi run examples/demo.mz
```

## API

Functions are listed in non-decreasing name-length order. All functions
return `{ok: false, error: "<fn>: <specific message>"}` when an argument
is invalid, and their plain value when the input is valid.

- `get(name)` — the value of environment variable `name` as a string,
  or `null` when it is not set. Empty or non-string names return
  `{ok: false, ...}`.
- `has(name)` — predicate. `true` when `name` is set (even to an empty
  string); `false` when unset or when the name is invalid.
- `get_or(name, default)` — the variable's value, or `default` when it
  is not set. Any value type is accepted as `default`.
- `get_int(name)` — strict integer parsing (optional leading `-`, then
  ASCII digits only; no spaces, underscores or other separators;
  magnitude capped at 9e17 to stay exact). Returns
  `{ok: true, value: n}` or a specific error for unset, empty, or
  non-numeric values.
- `require(name)` — like `get` but returns `{ok: true, value: v}` for
  set variables and `{ok: false, error: "require: environment variable
  '<name>' is not set"}` for missing ones — use it for configuration
  that must exist.
- `get_bool(name)` — case-insensitive boolean parsing: `1/true/yes/on`
  → `{ok: true, value: true}`, `0/false/no/off` →
  `{ok: true, value: false}`, anything else is a specific error.
- `home_dir()` — the value of `HOME` as a string, or `null` when unset.
- `snapshot(names_arr)` — a map with one entry per name in the array:
  the value (or `null`) for each variable. Rejects non-array input and
  non-string or empty elements.
- `sandbox_note()` — a string documenting the Mozhi filesystem sandbox,
  embedding the live `fs.get_root()` value: all fs paths resolve under
  that root and escaping it is rejected.
- `platform_hint()` — a short deterministic description of the detected
  platform class: `"windows (env OS=Windows_NT)"`,
  `"unix-like (posix-style HOME; linux or macos)"`, or
  `"unknown (no platform signals found)"`.

## Testing

```
mozhi test
```

No specific variable values are asserted. Tests check the missing /
invalid / not-set paths deterministically, and exercise the
`get_int` / `get_bool` success paths when the harness exports
`__MZ_ENV_TEST_INT=42` / `__MZ_ENV_TEST_BOOL=true` (the not-set branch
is asserted otherwise). The suite finishes with
`mz_env: all tests passed`.

## License

MIT — Copyright (c) 2026 mozhi-cb
