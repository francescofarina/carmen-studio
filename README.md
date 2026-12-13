# Carmen Studio

A dedicated macOS desktop workspace for composing, auditioning, analyzing, and engraving scores written in [Carmen](https://github.com/francescofarina/carmen-lang).

- **Platform:** Apple silicon Macs (`arm64`), macOS 14 (Sonoma) or later
- **Engine:** Embedded Carmen `0.14.4`
- **Website & Guide:** [carmen-lang.org/studio](https://carmen-lang.org/studio)

This repository distributes **compiled macOS preview binaries and release notes only**. The Studio desktop application source remains proprietary; the embedded Carmen language engine and CLI are open source under MIT / Apache-2.0.

---

## Download & Install

### Option 1 — Direct Download

Download the latest archive from [GitHub Releases](https://github.com/francescofarina/carmen-studio/releases/latest):

- [Carmen Studio 0.1 Preview 4 (`Carmen-Studio-Preview-arm64.zip`)](https://github.com/francescofarina/carmen-studio/releases/download/v0.1.0-preview.4/Carmen-Studio-Preview-arm64.zip)

Unzip the archive and drag **Carmen Studio.app** to **Applications**.

### Option 2 — Homebrew

```sh
brew install --cask francescofarina/tap/carmen-studio
```

---

## First Launch (Unsigned Preview)

Preview builds are distributed without a paid Apple Developer ID certificate. If macOS blocks launching **Carmen Studio.app** on first open:

1. Double-click **Carmen Studio.app** once and dismiss the dialog, then open **System Settings → Privacy & Security → Open Anyway**, **or**
2. Clear the download quarantine attribute in Terminal:

   ```sh
   xattr -cr "/Applications/Carmen Studio.app"
   ```

---

## Optional Notation Support (LilyPond)

Carmen Studio works offline for editing, piano roll inspection, 3D Harmonic Space, playback, MIDI, and MusicXML export. For engraved score previews and PDF part extraction, install LilyPond separately and select it via **Notation → Choose LilyPond…** (or **Carmen Studio → Settings…**):

```sh
brew install lilypond
```

Or download an official macOS package from [lilypond.org/download.html](https://lilypond.org/download.html).

---

## Licensing

- **Carmen Studio desktop app:** Proprietary compiled preview distribution.
- **Embedded Carmen engine & CLI:** Dual-licensed under [MIT](LICENSE.MIT) or [Apache 2.0](LICENSE.Apache).
