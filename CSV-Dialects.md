# CSV Dialects

CSV (Comma-Separated Values) is a text format for representing tabular data.

Despite its name, CSV files do not always use commas as field separators. Different applications and formats may use different separators, quote characters, and line-ending conventions.

These formatting rules are known as a **CSV dialect**.

Zarko represents these rules with the `Dialect` type.

## What defines a dialect?

A Zarko dialect controls three aspects of CSV formatting:

| Setting | Description | Example |
| --- | --- | --- |
| `separator` | Character separating fields | `,`, `;`, `\t` |
| `quote` | Character delimiting quoted fields | `"` |
| `line_ending` | Convention used to separate records | `.lf`, `.crlf` |

For example, consider this CSV data:

```csv
name;age;city
Alice;30;London
Bob;25;Paris
```

This format uses a semicolon instead of a comma as its field separator.

It can be represented with:

```zig
const dialect = Dialect{
    .separator = ';',
};
```

See [[Dialect]] for the complete configuration reference.

## Built-in dialects

Zarko provides predefined dialects for common formats, so you do not need to configure every option manually.

| Preset | Separator | Quote | Line ending |
| --- | --- | --- | --- |
| `Dialects.excel` | `,` | `"` | `.crlf` |
| `Dialects.tsv` | `\t` | `"` | `.lf` |
| `Dialects.semicolon` | `;` | `"` | `.lf` |

See [[Built‐in Dialects]] for details and examples.

## Custom dialects

If your CSV data uses a different convention, you can create a custom dialect.

For example, a tab-separated format using single quotes and CRLF line endings:

```zig
const dialect = Dialect{
    .separator = '\t',
    .quote = '\'',
    .line_ending = .crlf,
};
```

You can override only the settings that differ from the defaults. Any unspecified fields retain their default values.

## Line endings

CSV records can be separated using different line-ending sequences.

Zarko supports:

| Variant | Sequence |
| --- | --- |
| `.lf` | `\n` |
| `.cr` | `\r` |
| `.crlf` | `\r\n` |

The selected convention is configured through the `line_ending` field.

See [[Line Ending]] for more information.

## Choosing a dialect

When parsing a CSV file, choose a dialect that matches the file's formatting.

For example:

- Use `Dialects.excel` for comma-separated data using CRLF line endings.
- Use `Dialects.tsv` for tab-separated data.
- Use `Dialects.semicolon` for semicolon-separated data.
- Create a custom `Dialect` when none of the presets matches your data.

The dialect should describe the actual input format so that separators, quoted fields, and record boundaries are interpreted correctly.

## Related

- [[Dialect]]
- [[Built‐in Dialects]]
- [[Line Ending]]