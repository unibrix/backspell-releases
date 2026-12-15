# Backspell for macOS

Backspell fixes text typed in the wrong keyboard layout — `ghbdtn` becomes the Russian word for
"hello", `ghbdsn` the Ukrainian "hi", and `hello` typed on a Cyrillic layout comes back as `hello` —
for English, Russian and Ukrainian at the same time. It also
remembers the layout for each chat, tab and document and selects it when you go there.

## Install

1. Download the latest `Backspell-<version>.dmg` from [Releases](../../releases/latest).
2. Open it and drag Backspell to Applications.
3. Launch Backspell and allow it in System Settings → Privacy & Security → Accessibility. The
   first screen walks you through it.

Requires macOS 13 or later. The app is signed and notarized by UNIBRIXGLOBAL LIMITED.

## Updates

Backspell asks, on its second launch, whether it may check for updates automatically. If you
agree, once a day it reads `appcast.xml` from this repository, and nothing else: no account, no
telemetry, nothing about you or what you type. Updates are signed; Backspell installs only a
version signed with its own key. You can turn the check off in Settings → About, and an
organization can switch it off for everyone with the managed key `SUEnableAutomaticChecks`.

## Privacy

Backspell never stores, logs or sends what you type. The update check above is the only
connection it ever makes.

This repository holds releases and the update feed only.
