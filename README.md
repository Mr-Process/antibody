<div align="center">

<img src="docs/banner.svg" alt="antibody — One property, 128 random tapes." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-e11d48?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-e11d48?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-e11d48?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-60a5fa?style=flat-square)](https://novaterraventures.digital/antibody/)

**One property, 128 random tapes.**


Site: https://novaterraventures.digital/antibody/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

A small Blood project — A property-based test of std.sort.sort_by_key written in Blood..

![antibody running in a terminal](docs/screenshot.png)

## What it does

- `sort_is_sorted()` runs a `verify.compare` property over random `Vec<u64>` tapes (12 elements each, 128 trials, seed 41).
- The property sorts each vector with `sort_by_key` and checks that every adjacent pair is non-decreasing.
- `blood test` runs the property once; `blood_verify` prints a pointer to `blood test`.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build          # produces ./blood_verify
```

## Usage

```sh
$ blood test
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0

$ ./blood_verify
blood-verify: run `blood test`
```

## Tests

Run on 2026-12-29 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0`

## How it works

- `verify.compare` takes a witness generator, the property, and a postcondition; each trial draws a fresh 12-element vector.
- `sort_by_key { x => x }` is the function under test.
- The loop returns `false` on the first out-of-order pair; otherwise the property holds.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Source |
| `package.lock` | Lock file |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/antibody/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
