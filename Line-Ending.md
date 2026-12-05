# Line Ending

`LineEnding` defines the line-ending convention used by a CSV dialect.

Zarko supports three common line-ending formats:

- LF (`\n`)
- CR (`\r`)
- CRLF (`\r\n`)

## Definition

`LineEnding` is used by [[Dialect]] to determine how the parser recognizes the end of a CSV record.

```zig
pub const LineEnding = enum {
    lf,
    cr,
    crlf,
};
```

## LF

LF (Line Feed) uses a single line-feed character:

```text
\n
```

It is commonly used on Unix-like systems, including Linux and macOS.

To configure a dialect to use LF:

```zig
const dialect = Dialect{
    .line_ending = .lf,
};
```

LF is also the default line-ending value for `Dialect`.

## CR

CR (Carriage Return) uses a single carriage-return character:

```text
\r
```

To configure a dialect to use CR:

```zig
const dialect = Dialect{
    .line_ending = .cr,
};
```

## CRLF

CRLF (Carriage Return + Line Feed) consists of two characters:

```text
\r\n
```

It is commonly used by Windows applications.

The built-in [[Built‐in Dialects#Excel]] dialect uses CRLF.

To configure a dialect to use CRLF:

```zig
const dialect = Dialect{
    .line_ending = .crlf,
};
```

## Comparison

| Variant | Sequence | Common usage |
| --- | --- | --- |
| `.lf` | `\n` | Unix, Linux, macOS |
| `.cr` | `\r` | Legacy systems |
| `.crlf` | `\r\n` | Windows |

## How Dialect uses it

`Dialect.isLineEnding()` checks whether the configured line-ending sequence starts at a specified position in the input.

For LF, it checks for `\n`:

```zig
.line_ending = .lf
```

For CR, it checks for `\r`:

```zig
.line_ending = .cr
```

For CRLF, it checks for both `\r` and `\n`:

```zig
.line_ending = .crlf
```

Both bytes must be present for a CRLF sequence to be recognized.

## Related

- [[CSV Dialects]]
- [[Dialect]]
- [[Built‐in Dialects]]