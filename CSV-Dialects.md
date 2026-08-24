# CSV Dialects

CSV is not a single rigid format. Different applications use different
field separators, quote characters, and line-ending conventions.

Zarko represents these formatting rules with a [`Dialect`](Dialect).

## Configuration

A dialect defines:

- Field separator
- Quote character
- Line ending

See \[[Dialect]\] for the complete API.

## Built-in dialects

Zarko provides several common presets:

- \[[Built‐in Dialects#Excel]\]
- \[[Built‐in Dialects#TSV]\]
- \[[Built‐in Dialects#Semicolon]\]

The full list can be found in \[[Built‐in Dialects]\].

For formats that don't match these presets, you can create a custom
\[[Dialect]\].

## Line endings

Zarko supports:

- LF (`\n`)
- CR (`\r`)
- CRLF (`\r\n`)

See \[[Line Ending]\] for details.

