# Runrove

Runrove runs and manages AI coding agents from one place — on your computer and
from your phone.

> **Preview.** Free to use for now. The provider may change or end free
> availability at any time. See [LICENSE](LICENSE) for the full terms.

## Intro

https://github.com/AnyRove/runrove/releases/download/v0.1.58/Runrove-intro.mp4

If the player does not load, [download the intro video](https://github.com/AnyRove/runrove/releases/download/v0.1.58/Runrove-intro.mp4).

## Download

Latest release: **v0.1.58** — see [Releases](../../releases/latest).

| Platform | File |
|----------|------|
| macOS · Apple Silicon | `Runrove-0.1.58-arm64.dmg` |
| macOS · Intel | `Runrove-0.1.58-x64.dmg` |
| Windows | `Runrove-Setup-0.1.58.exe` |
| Android | `Runrove-0.1.58.apk` |

## Install notes

**macOS** — the app is ad-hoc signed. On first launch macOS may say it "cannot
be opened because the developer cannot be verified." Right-click the app in
Applications and choose **Open**, or run once:

```
xattr -dr com.apple.quarantine /Applications/Runrove.app
```

**Windows** — SmartScreen may warn on first run. Choose **More info → Run
anyway**.

**Android** — allow installing from your browser or file manager, then open the
`.apk`.

## Verify your download

Each release ships a `SHA256SUMS.txt`. Check a file against it, e.g. on macOS:

```
shasum -a 256 -c SHA256SUMS.txt
```

## Feedback

Open an issue in this repository.
