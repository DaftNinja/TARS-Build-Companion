# TARS V3.1 build companion

A step-by-step build app for TARS V3.1, a fork of [TARS-AI V3](https://github.com/TARS-AI-Community/TARS-AI/wiki/V3) with redesigned hands, arms, shoulders and leg mounts. V3.1 has not been merged into the official project yet.

## Get the app

**Open it online: <https://daftninja.github.io/TARS-Build-Companion/>**

That works on a computer, phone or tablet, with nothing to download, and it's always the latest version. Your progress is saved in the browser you use.

To use it without an internet connection, get your own copy with one of the options below. There is nothing to install or build. You download the files and open one of them in an up-to-date browser such as Chrome, Edge, Firefox or Safari. Your own copy keeps its progress separately from the online one.

### Option 1: download a zip

This is the easiest way, and you don't need a GitHub account or Git.

1. On the [repository page](https://github.com/DaftNinja/TARS-Build-Companion), click the green **Code** button, then **Download ZIP**.
2. Unzip it. On Windows, right-click the zip and choose **Extract All**. On a Mac, double-click it. Don't open the app from inside the zip, because it can't find its other files there.
3. Move the unzipped folder somewhere you'll keep it, such as Documents.
4. Open the folder and double-click `index.html`. The app opens in your browser at step 1.

### Option 2: use Git

Choose this if you already have [Git](https://git-scm.com/downloads) and want an easy way to update.

```
git clone https://github.com/DaftNinja/TARS-Build-Companion.git
cd TARS-Build-Companion
```

Then open `index.html`. You can double-click it, or use one of these:

- Windows: `start index.html`
- Mac: `open index.html`
- Linux and Raspberry Pi: `xdg-open index.html`

## Use your own copy on a phone or tablet

The online version is the easy way to do this. To use your own copy instead, follow these steps. Phones and tablets don't reliably open a downloaded folder like this one, so let your computer serve it. The computer needs [Python 3](https://www.python.org/downloads/), and both devices must be on the same Wi-Fi.

1. In a terminal in the app's folder, run `python3 -m http.server 8000`. On Windows, use `py -m http.server 8000`.
2. Find the computer's IP address. Run `ipconfig` on Windows, `ipconfig getifaddr en0` on a Mac, or `hostname -I` on Linux.
3. On the phone or tablet, go to `http://` followed by that address and `:8000`, for example `http://192.168.1.50:8000`.

Press Ctrl+C in the terminal to stop. Anyone on the same network can open the page while it's running.

## Update your own copy

Your progress is saved in the browser you used, on that device. It isn't in the app's folder, and it doesn't move to other browsers or devices. Keep the folder in the same place when you update, because some browsers treat a moved page as a new one.

- **Zip:** download the new zip and copy its files over the old ones, in the same folder.
- **Git:** run `git pull` in the folder.

Then reload the page.

## If something goes wrong

- **You see code instead of the app:** you clicked `index.html` on GitHub. Use the online link above, or download the files and open your own copy.
- **The page is blank or has no pictures:** the app is still inside the zip, or `index.html` was moved on its own. Unzip everything and keep the files together.
- **Pictures show instead of the 3D model:** your browser can't draw 3D. Turn on hardware acceleration in its settings or try another browser. The pictures cover the same steps.
- **The text looks plain:** the app loads its fonts from Google. It still works without them.

## Host it yourself

The online version is served by GitHub Pages from the `main` branch, so a push to `main` updates it. To host another one, copy these files to any static web host, such as GitHub Pages, and open `index.html`. There is no build step or server code.

## How it's put together

All steps, prints, parts, wiring, servo and fix text is in `data.js`. The page and 3D viewer are in `index.html` and `app.js`.

The 3D library is three.js 0.149 (MIT licence), included in `files`. Browsers that can't draw 3D show the pictures in `files/steps`.

The Print page makes ready-arranged plates as 3MF files. `plate.js` builds them in the browser from the shapes in `files/mesh` and the layouts in `files/plates.js`. It zips them with fflate 0.8.2 (MIT licence), also in `files`.

## Credits and licence

Based on the mechanical puppet designs by Christopher Nolan, Nathan Crowley, and the production team who originally brought TARS to life. This is a fan-made project based on the character TARS from the film *Interstellar*.

- **Original:** miniaturized CAD by Charlie Diaz, [published on Hackster.io in 2023](https://www.hackster.io/charlesdiaz/how-to-build-your-own-replica-of-tars-from-interstellar-224833) and listed there as GPL3+.
- **First updates:** Andrew ([Daft Ninja](https://github.com/DaftNinja)) updated Charlie Diaz's STEP files and shared the work in the Hackster.io thread.
- **TARS-AI and [V1](https://github.com/TARS-AI-Community/TARS-AI/tree/V1/3d%20Printer%20Files/A.%20Required):** started by [pyrater](https://github.com/pyrater/TARS-AI) in December 2024 from those updated files, and later moved to the TARS-AI Community repository. Simplified legs by Manthis.
- **[V2](https://github.com/TARS-AI-Community/TARS-AI/tree/V2/3d%20Printer%20Files/A.%20Required):** contributors alexander-wang03, atomikspace, Autosuffisant, BiosUp, DaftNinja, holmesha, latishab, mossed1, mspierg, pyrater, sirbitsalot, URL42, xanomanox.
- **[V3](https://github.com/TARS-AI-Community/TARS-AI/tree/V3/3d%20Printer%20Files/A.%20Required):** the version V3.1 is built on. Contributors: everyone listed for V2, plus rob_67 and robottwo. Contains contributions by Charles-Olivier Dion (AtomikSpace).
- **V3.1:** redesigned hands, arms, shoulders and leg mounts by [Daft Ninja](https://github.com/DaftNinja).

This app was split out of the TARS-AI repository, which is published under CC BY-NC 4.0. The same [licence](LICENSE) applies here. See [ATTRIBUTION.md](ATTRIBUTION.md) and [DUAL-LICENSE.md](DUAL-LICENSE.md).
