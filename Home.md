# Zarko

Zarko is a CSV parsing and writing library for [Zig](https://ziglang.org/).

It provides a simple way to work with CSV data while supporting configurable dialects, quoted fields, escaped quotes, and different line endings.

## Features

- Parse CSV data from memory
- Read and write CSV files
- Support quoted fields and escaped quotes
- Configure field separators, quote characters, and line endings
- Manage parsed records with an allocator

## Installation

Fetch Zarko with:

```bash
zig fetch --save https://github.com/TynK-M/zarko/archive/HEAD.tar.gz
```

Add it to your `build.zig`:

```zig
const zarko_dep = b.dependency("zarko", .{
    .target = target,
    .optimize = optimize,
});

exe.root_module.addImport("zarko", zarko_dep.module("zarko"));
```

Then import it in your Zig source:

```zig
const zarko = @import("zarko");
```

## Examples

The repository includes examples covering parsing CSV data, reading CSV files, and writing CSV files.

| Example | Source file |
| --- | --- |
| Parser | `examples/parser.zig` |
| File parser | `examples/file_parser.zig` |
| File writer | `examples/file_writer.zig` |

See the [Zarko repository](https://github.com/TynK-M/zarko) for the complete source code and build instructions.

## Memory management

The parser does not own the input CSV data. Keep the input alive while records contain fields borrowed from it.

Each parsed `Record` owns its field slice and any additional allocated data, such as data produced when processing escaped quotes.

Records must be deinitialized by the caller using the allocator:

```zig
defer record.deinit(allocator);
```

The parser does not automatically deinitialize records that have already been returned.

## Documentation

### Guides

- [[CSV Dialects]] — understand CSV dialects and their configuration.

### API reference

- [[Dialect]] — configure separators, quote characters, and line endings.
- [[Built‐in Dialects]] — use predefined dialect configurations.
- [[Line Ending]] — understand supported line-ending conventions.

## License

Zarko is released under the MIT License.