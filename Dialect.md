# Dialect

`Dialect` defines the formatting rules used when parsing CSV data.

A dialect controls three aspects of CSV formatting:

- The field separator
- The quote character
- The line-ending convention

## Definition

```zig
pub const Dialect = struct {
    separator: u8 = ',',
    quote: u8 = '"',
    line_ending: LineEnding = .lf,
};
```

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `separator` | `u8` | `','` | Character separating fields |
| `quote` | `u8` | `'"'` | Character delimiting quoted fields |
| `line_ending` | `LineEnding` | `.lf` | Line-ending convention |

## Default dialect

Creating a `Dialect` without specifying any fields uses the default configuration:

```zig
const dialect = Dialect{};
```

This is equivalent to:

```zig
const dialect = Dialect{
    .separator = ',',
    .quote = '"',
    .line_ending = .lf,
};
```

## Custom dialects

Any field can be overridden when creating a dialect.

For example, a semicolon-separated format:

```zig
const dialect = Dialect{
    .separator = ';',
};
```

A tab-separated format:

```zig
const dialect = Dialect{
    .separator = '\t',
};
```

You can also configure multiple options together. For example, a format using semicolons, single quotes, and CRLF line endings:

```zig
const dialect = Dialect{
    .separator = ';',
    .quote = '\'',
    .line_ending = .crlf,
};
```

## Methods

### `isSeparator`

```zig
pub fn isSeparator(self: *Dialect, c: u8) bool
```

Returns `true` when `c` matches the configured field separator.

```zig
var dialect = Dialect{};

dialect.isSeparator(','); // true
dialect.isSeparator(';'); // false
```

### `isQuote`

```zig
pub fn isQuote(self: *Dialect, c: u8) bool
```

Returns `true` when `c` matches the configured quote character.

```zig
var dialect = Dialect{};

dialect.isQuote('"');  // true
dialect.isQuote('\''); // false
```

### `isLineEnding`

```zig
pub fn isLineEnding(
    self: *Dialect,
    input: []const u8,
    pos: usize,
) bool
```

Checks whether the configured line-ending sequence starts at position `pos` in `input`.

The sequence depends on the configured `LineEnding`:

| Line ending | Sequence |
| --- | --- |
| `.lf` | `\n` |
| `.cr` | `\r` |
| `.crlf` | `\r\n` |

For `.crlf`, both bytes must be present for the method to return `true`.

## Built-in dialects

Zarko provides predefined dialect configurations for common CSV formats.

The available presets are:

- `excel`
- `tsv`
- `semicolon`

See [[Built‐in Dialects]] for their configuration and usage.

## Related

- [[CSV Dialects]]
- [[Built‐in Dialects]]
- [[Line Ending]]# Dialect

`Dialect` defines the formatting rules used when parsing CSV data.

A dialect controls three aspects of CSV formatting:

- The field separator
- The quote character
- The line-ending convention

## Definition

```zig
pub const Dialect = struct {
    separator: u8 = ',',
    quote: u8 = '"',
    line_ending: LineEnding = .lf,
};
```

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `separator` | `u8` | `','` | Character separating fields |
| `quote` | `u8` | `'"'` | Character delimiting quoted fields |
| `line_ending` | `LineEnding` | `.lf` | Line-ending convention |

## Default dialect

Creating a `Dialect` without specifying any fields uses the default configuration:

```zig
const dialect = Dialect{};
```

This is equivalent to:

```zig
const dialect = Dialect{
    .separator = ',',
    .quote = '"',
    .line_ending = .lf,
};
```

## Custom dialects

Any field can be overridden when creating a dialect.

For example, a semicolon-separated format:

```zig
const dialect = Dialect{
    .separator = ';',
};
```

A tab-separated format:

```zig
const dialect = Dialect{
    .separator = '\t',
};
```

You can also configure multiple options together. For example, a format using semicolons, single quotes, and CRLF line endings:

```zig
const dialect = Dialect{
    .separator = ';',
    .quote = '\'',
    .line_ending = .crlf,
};
```

## Methods

### `isSeparator`

```zig
pub fn isSeparator(self: *Dialect, c: u8) bool
```

Returns `true` when `c` matches the configured field separator.

```zig
var dialect = Dialect{};

dialect.isSeparator(','); // true
dialect.isSeparator(';'); // false
```

### `isQuote`

```zig
pub fn isQuote(self: *Dialect, c: u8) bool
```

Returns `true` when `c` matches the configured quote character.

```zig
var dialect = Dialect{};

dialect.isQuote('"');  // true
dialect.isQuote('\''); // false
```

### `isLineEnding`

```zig
pub fn isLineEnding(
    self: *Dialect,
    input: []const u8,
    pos: usize,
) bool
```

Checks whether the configured line-ending sequence starts at position `pos` in `input`.

The sequence depends on the configured `LineEnding`:

| Line ending | Sequence |
| --- | --- |
| `.lf` | `\n` |
| `.cr` | `\r` |
| `.crlf` | `\r\n` |

For `.crlf`, both bytes must be present for the method to return `true`.

## Built-in dialects

Zarko provides predefined dialect configurations for common CSV formats.

The available presets are:

- `excel`
- `tsv`
- `semicolon`

See [[Built‐in Dialects]] for their configuration and usage.

## Related

- [[CSV Dialects]]
- [[Built‐in Dialects]]
- [[Line Ending]]