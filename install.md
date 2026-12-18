---
title: Install the Optanik apps on Windows, Mac and Linux
---

## Mac (Homebrew)

```sh
brew install --cask optanik/tap/optanik            # Optanik: RMM, remote desktop and patching
brew install --cask optanik/tap/optanik-keyring    # Optanik Keyring: team password manager
brew install --cask optanik/tap/optanik-ticketing  # Optanik Ticketing: help desk
brew install --cask optanik/tap/optameet           # OptaMeet: video meetings
```

Signed with Optanik LLC's Developer ID and notarized by Apple. macOS 13 or later. Source: [Optanik/homebrew-tap](https://github.com/Optanik/homebrew-tap).

## Windows

Download from [optanik.com/download](https://optanik.com/download). The installers are signed by Optanik LLC and install per user with no admin rights; for every user on a PC, run `OptanikSetup.exe /S /ALLUSERS` from an elevated prompt. winget listings (`Optanik.Optanik`, `Optanik.Keyring`, `Optanik.Ticketing`, `Optanik.OptaMeet`) are in review.

## Linux

```sh
curl -fsSL https://optanik.com/install/linux | sh                 # Optanik
curl -fsSL https://optanik.com/install/linux | sh -s keyring      # Optanik Keyring
curl -fsSL https://optanik.com/install/linux | sh -s ticketing    # Optanik Ticketing
curl -fsSL https://optanik.com/install/linux | sh -s optameet     # OptaMeet
```

## The agent

To manage a computer with Optanik, install the agent from your workspace: sign in at [app.optanik.com](https://app.optanik.com) and open **Agent Install**.
