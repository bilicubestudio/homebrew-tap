# bilicubestudio/tap

Homebrew tap for [BilicFont Editor](https://github.com/bilicubestudio/bilicfont-editor), a desktop font editor on a headless FontForge engine.

```sh
brew install --cask bilicubestudio/tap/bilicfont-editor
```

The cask in `Casks/` is updated automatically when a new version is released.

The app is not yet signed with an Apple Developer ID, so macOS blocks the first launch. To open it once installed, run:

```sh
xattr -dr com.apple.quarantine "/Applications/BilicFont Editor.app"
```
