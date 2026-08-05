# Nib tap

Homebrew tap for [Nib](https://github.com/jasp-nerd/nib), a small, native API client for macOS.

```sh
brew trust --tap jasp-nerd/nib
brew install --cask jasp-nerd/nib/nib
```

The first line is required: Homebrew 6 will not load a third-party tap until you say you trust it.

Nib is self-signed rather than notarized, so macOS quarantines the download. The cask's `postflight`
clears that flag on every install and update, which is why there is nothing to run afterwards.

The formula builds from source instead. It needs a full Xcode install, so it is there for people who
compile on principle rather than as a normal way to get the app.

Version and checksum in `Casks/nib.rb` are rewritten automatically by the release workflow in the
main repository. Editing them by hand will be overwritten.
