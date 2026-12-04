# Changelog

All notable changes to [anacrolix/bargle](https://github.com/anacrolix/bargle) are documented in this file.

## [v2.1.0] - 2026-12-02

Adds the argument kinds a bargle v1-style command line needs (negatable flags, repeated
positionals, subcommands, required arguments), more integer types, and fixes for help output.

**Breaking changes:**

- `Positional` returns the concrete `*positional` type instead of `Arg`, so callers can see
  whether it matched. Code that stores the result in an `Arg` variable keeps working (#1, `1d3ecdc`)
- `WithDesc`'s result also implements `ArgWrapper`. This only breaks code that names the old
  anonymous interface type (#1, `1d3ecdc`)

**Behaviour changes:**

- Integer values too large for an `int32`, `uint32` or other narrow target are rejected instead of
  silently truncated (#1, `1d3ecdc`)

Changes:

- Add `Flag`, a boolean switch matching `--key` and `--no-key` (with an optional inline value), and
  `OptionFlag`, which keeps unset distinct from false (#1, `1d3ecdc`)
- Add `Positionals` for repeated positional arguments, `ParseCounter` and `Parser.Require` to check
  required arguments after parsing (#1, `1d3ecdc`)
- Add `Subcommand` and `ParseSubcommand`, bundling a command word with its description and parsing
  (#1, `1d3ecdc`)
- The builtin unmarshaler supports every integer width (`int8`, `int16`, `int64`, `uint`, `uint8`,
  `uint16`) (#1, `1d3ecdc`)
- Export `UnmarshalFunc`, and add `WithArgTypes` to change the argument type shown in help, for
  example "bytes" instead of "string" (#1, `1d3ecdc`)
- `WithDesc` no longer hides the wrapped argument's interfaces: wrappers expose what they wrap
  through `ArgWrapper`, and `UnwrapArgAs` finds an interface anywhere in the chain. Described
  positionals show their metavar and current value in help again (#1, `1d3ecdc`)
- Help output no longer panics for arguments whose unmarshaler doesn't track a value, and values are
  no longer formatted with `%q` (so a bool prints as `false`, not `%!q(bool=false)`) (#1, `1d3ecdc`)
- Tests use go-quicktest/qt, and CI builds and tests every push (#2, #3)
