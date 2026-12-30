# Widewindow Manifold

Your app's screens and flows on a canvas, captured from the running app, to look at, compare and annotate with Claude.

This page is where you download Manifold for the Claude desktop app. It's early: it has been installed this way on one Mac so far.

> **Not here yet.** The first file to download is on its way. Until it's listed under Releases, there's nothing to install.

## Install

You need a Mac with Apple silicon (M1 or later) and the [Claude desktop app](https://claude.ai/download).

1. Download `widewindow-manifold-<version>.mcpb` from the [latest release](../../releases/latest), under **Assets**.
2. Double-click the file. Claude opens and shows what the extension is.
3. Press **Install**, and **Install** again when Claude asks.

If nothing opens, the same is in Claude's Settings → **Extensions** → **Advanced settings** → **Install Extension…**.

Then, in a new Code session in your app's folder, ask Claude:

> Put this app on the canvas

## Before you install

- **Claude will warn you** that the extension can reach everything on your computer, and that its developer isn't verified. Both are true of any extension that isn't from Anthropic's own list. Install it only if you trust where you got it.
- **What it brings.** Manifold itself, and a Git of its own, so your Mac needs neither Node nor Git. With no Chrome on the Mac, it downloads a small Chromium from Google once (about 105 MB) to take its pictures.
- **What it does with your files.** Manifold runs on your computer. It reads your app's folder, and keeps its own data in `~/Library/Application Support/Canv`. It changes your app's code only where you ask for a version of a screen, and that goes in a folder of its own.
- **What leaves your computer.** Nothing, unless you connect a project to GitHub or publish a version.

## Update

Download the newer file and install it the same way. Your projects and annotations stay.

## Remove

In Claude: Settings → **Extensions**, then remove Widewindow Manifold there.
 Your projects and annotations stay in `~/Library/Application Support/Canv`; delete that folder too if you want them gone.

## Check your download

Each release lists the file's SHA-256. To compare:

```
shasum -a 256 widewindow-manifold-<version>.mcpb
```

## Licence

Manifold is under the MIT licence. It comes with Git, which is under the GNU General Public License, version 2; `THIRD-PARTY.md` inside the file says where Git's source is.
