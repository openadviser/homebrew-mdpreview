# MD Preview for Homebrew

This tap distributes [MD Preview](https://github.com/openadviser/mdpreview), a Markdown editor and Quick Look extension for macOS 13 and later.

**Status:** Preparing the first release. No installable cask has been published yet.

## Install after the first release

```sh
brew tap openadviser/mdpreview
brew trust --cask openadviser/mdpreview/mdpreview
brew install --cask openadviser/mdpreview/mdpreview
```

Open MD Preview once, then enable the Quick Look extension in System Settings. To update, run `brew upgrade --cask mdpreview`.

## Maintainers

For the first release, follow the [bootstrap instructions](https://github.com/openadviser/mdpreview/blob/main/docs/how-to/release-a-new-version.md#bootstrap-the-homebrew-cask-first-release-only). Copy the [cask template](https://github.com/openadviser/mdpreview/blob/main/homebrew/mdpreview.rb) to `Casks/mdpreview.rb` and set the version and SHA-256 from the **published**, signed and stapled DMG. Never substitute a rehearsal checksum. Remove the status notice above and enable the cask bump once that file is on `main`.

For subsequent releases, review the automated pull request against the published DMG before merging. The tap name is `openadviser/mdpreview`; its GitHub repository is `openadviser/homebrew-mdpreview`.
