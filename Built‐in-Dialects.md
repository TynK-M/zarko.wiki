# Built-in Dialects

Zarko provides several predefined CSV dialects for common formats. These
presets can be used directly instead of constructing a `Dialect` manually.

The presets are defined in `dialects.zig`.

## Excel

```zig
const dialect = Dialects.excel;
```

The Excel dialect uses:

| Option | Value |
| ----------- | ------- |
| Separator | `,` |
| Quote | `"` |
| Line ending | `.crlf` |

Equivalent to:

```zig
const dialect = Dialect{
    .separator = ',',
    .quote = '"',
    .line_ending = .crlf,
};
```

Use this preset for CSV files following the common Excel convention.

## TSV

TSV (Tab-Separated Values) uses a tab character between fields.

```zig
const dialect = Dialects.tsv;
```

Configuration:

| Option | Value |
| ----------- | ----- |
| Separator | `\t` |
| Quote | `"` |
| Line ending | `.lf` |

Equivalent to:

```zig
const dialect = Dialect{
    .separator = '\t',
    .quote = '"',
    .line_ending = .lf,
};
```

## Semicolon

The semicolon dialect uses `;` instead of `,` to separate fields.

```zig
const dialect = Dialects.semicolon;
```

Configuration:

| Option | Value |
| ----------- | ----- |
| Separator | `;` |
| Quote | `"` |
| Line ending | `.lf` |

Equivalent to:

```zig
const dialect = Dialect{
    .separator = ';',
    .quote = '"',
    .line_ending = .lf,
};
```

## Summary

| Preset | Separator | Quote | Line ending |
| ----------- | --------- | ----- | ----------- |
| `excel` | `,` | `"` | `.crlf` |
| `tsv` | `\t` | `"` | `.lf` |
| `semicolon` | `;` | `"` | `.lf` |

If none of these formats matches your input, create a custom \[[Dialect]\].

## Related

- \[[CSV Dialects]\]
- \[[Dialect]\]
- \[[Line Ending]\]
