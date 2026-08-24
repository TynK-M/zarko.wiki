# Line Ending

`LineEnding` defines the line-ending convention used by a CSV dialect.

Zarko supports the three common line-ending formats:

- LF (`\n`)
- CR (`\r`)
- CRLF (`\r\n`)

## Definition

`LineEnding` is used by \[[Dialect]\] to determine how the parser recognizes
the end of a CSV record.

```zig
pub const LineEnding = enum {
    lf,
    cr,
    crlf,
};
```

## LF

LF uses a single line-feed character:

```text
\n
```

This is the standard line-ending convention on Unix-like systems, including
Linux and macOS.

In a `Dialect`:

```zig
const dialect = Dialect{
    .line_ending = .lf,
};
```

This is also the default value for `Dialect`.

## CR

CR uses a single carriage-return character:

```text
\r
```

In a `Dialect`:

```zig
const dialect = Dialect{
    .line_ending = .cr,
};
```

## CRLF

CRLF uses two characters:

```text
\r\n
```

This is commonly used by Windows applications and is the line-ending
convention used by the built-in \[[Built-in Dialects#Excel|Excel]\] dialect.

```zig
const dialect = Dialect{
    .line_ending = .crlf,
};
```

## Comparison

| Variant | Bytes | Common usage |
| ------- | ------ | ------------------ |
| `.lf` | `\n` | Unix, Linux, macOS |
| `.cr` | `\r` | Legacy systems |
| `.crlf` | `\r\n` | Windows, Excel |

## How `Dialect` uses it

`Dialect.isLineEnding()` checks the input according to the configured
`LineEnding`.

For `.lf`, it checks for `\n`:

```zig
.line_ending = .lf
```

For `.cr`, it checks for `\r`:

```zig
.line_ending = .cr
```

For `.crlf`, it checks for both `\r` and `\n`:

```zig
.line_ending = .crlf
```

For `.crlf`, both bytes must be present at the specified position for the
line ending to be recognized.

## Related

- \[[CSV Dialects]\]
- \[[Dialect]\]
- \[[Built‐in Dialects]\]
