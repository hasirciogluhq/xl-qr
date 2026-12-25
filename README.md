# xl-qr

QR codes for the terminal and as SVG for [xlang](https://github.com/hasirciogluhq/xlang).

[![ci](https://github.com/hasirciogluhq/xl-qr/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-qr/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-qr
xl pkg install
```

## Usage

```xlang
from "std" import print
from "github.com/hasirciogluhq/xl-qr" import encodeQr, toAnsi

@entry fn main() -> i32 {
    local code = encodeQr("https://github.com/hasirciogluhq/xlang").unwrap()
    print(&toAnsi(&code))
    return 0
}
```

`encodeQr` makes the smallest code the text fits into. Its error says that the text is too long. A second argument says how much of the
code may be missing or dirty:

| `Level` | Readable without | Bytes that fit |
|---|---|---|
| `Low` | 7 % | 2953 |
| `Medium`, the default | 15 % | 2331 |
| `Quartile` | 25 % | 1663 |
| `High` | 30 % | 1273 |

Digits, and capital letters with ` $%*+-./:`, take less room than other text. When a higher level fits into a code of the same size, it is
used.

| Drawing | |
|---|---|
| `toAnsi(&code)` | text in black and white for any terminal |
| `toText(&code)` | plain text, right on a dark terminal: the light modules are drawn |
| `toSvg(&code)`, `toSvg(&code, dark, light)` | a picture that scales; colors as in CSS, `"none"` for an open background |

For a drawing of your own, `code.size` is the number of modules on each side and `code.at(x, y)` says whether one is dark. Leave four
light modules on every side; scanners need them.

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the examples above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
