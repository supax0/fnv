<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# fnv

**The FNV-1a hash, and maps keyed by text**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

A small, fast hash whose result is the same on every machine and in every run, which makes it suitable for tool data, caches and tables with trusted keys.

## Features

- 32-bit FNV-1a over bytes and text
- A hasher for the standard library's maps and sets
- Stable combination of several hashes into one
- A map from text to index, and a set of texts

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add fnv
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `fnv.hash` | `فنڤ.تجزئة` | The hash function and the hasher |
| `fnv.combine` | `فنڤ.دمج` | Combining hashes |
| `fnv.text_index_map` | `فنڤ.خريطة_نص_فهرس` | The text map and the text set |

## Notes

- The hash is not secure. Do not use it for keys that an attacker can choose; the standard library's default hasher is made for those.

## License

[MIT](../../LICENSE)
