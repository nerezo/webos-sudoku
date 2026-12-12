# webOS Sudoku

A tiny, dependency-free Sudoku app for LG webOS TVs. Pure HTML/CSS/JS, no
frameworks, works on old webOS 3.x Chromium engines as well as modern ones.

- Package size: ~6 KB
- No network access, no ads, no tracking
- Playable with a Magic Remote (pointer clicks) or a classic D-pad remote
  (arrow keys + number keys)

## Install

### Homebrew Channel (recommended)

Available through the [Homebrew App Store](https://www.webosbrew.org/) once
listed. Search for "Sudoku".

### Manual install

1. Install [Homebrew Channel](https://www.webosbrew.org/) on your TV and
   enable root SSH.
2. Download the latest `.ipk` from the
   [Releases](https://github.com/nerezo/webos-sudoku/releases) page.
3. Install it via the Homebrew Channel app's "Install from URL" option, or
   side-load it with `ares-install`.

## Build from source

```sh
npm install -g @webosbrew/ares-cli
ares-package app -o dist
```

## License

MIT, see [LICENSE](LICENSE).
