# Building Carino DICOM Editor

A release is the desktop app (`desktop/`: Electron 31 around the same page as the website, no native modules)
as installers for Linux, macOS and Windows, each OS in both x86-64 and Arm64. A `v*` tag pushed to Forgejo
starts `.forgejo/workflows/release.yml`: its `linux` job builds both Linux architectures on the Beelink, its
`macos` job both Mac architectures on the Mac, and each attaches its files to the Forgejo release. The
Windows installers are built on GitHub by `.github/workflows/desktop-build.yml` once the tag is published
there, and exist only on the GitHub release. The web version (the repository root) has no build step and no
release files.

## Release files

| Platform | Architecture | Files | Built on | Job |
|---|---|---|---|---|
| Linux | x86-64 | `Carino-DICOM-Editor-<v>-x86_64.AppImage`, `Carino-DICOM-Editor-<v>-x86_64.rpm`, `Carino-DICOM-Editor-<v>-amd64.deb` | Beelink (`docker`, node:22-bookworm) | `linux` |
| Linux | Arm64 | `Carino-DICOM-Editor-<v>-arm64.AppImage`, `Carino-DICOM-Editor-<v>-aarch64.rpm`, `Carino-DICOM-Editor-<v>-arm64.deb` | Beelink (`docker`, node:22-bookworm, cross-built by electron-builder) | `linux` |
| macOS | Arm64 | `Carino-DICOM-Editor-<v>-arm64.dmg`, `Carino-DICOM-Editor-<v>-arm64.zip` | Mac (`macos`, the Mac's own Node) | `macos` |
| macOS | x86-64 | `Carino-DICOM-Editor-<v>-x64.dmg`, `Carino-DICOM-Editor-<v>-x64.zip` | Mac (`macos`, cross-built on Apple silicon) | `macos` |
| Windows | x86-64 | `Carino-DICOM-Editor-Setup-<v>-x64.exe` | GitHub (windows-latest, Node 20) | `desktop-build.yml` on GitHub |
| Windows | Arm64 | `Carino-DICOM-Editor-Setup-<v>-arm64.exe` | GitHub (windows-latest, Node 20) | `desktop-build.yml` on GitHub |

Each Forgejo job attaches `SHA256SUMS-<job>.sig`: its files' hashes with the version and channel, signed with
Carino's build key. No SBOM is attached. The repository's `sbom.spdx.json` covers `vendor/` and `fonts/`
and every build checks it is current; the Electron dependencies are in `desktop/package-lock.json`.

Testing builds: release.yml also builds `main` every night (09:00 UTC) when it has commits since the last
one, and whenever it's started without a tag (`git/ci run Carino-DICOM-Editor release.yml`). Each is the
Forgejo pre-release `testing-<YYYYMMDD>.<run>`, `<v>` = the newest tag, then `+testing.<YYYYMMDD>.<run>`
(`1.2.0+testing.20261127.12`), given to electron-builder on its command line, never committed. The newest
five are kept. They have the Linux and macOS files only: no Windows installers, since they never go to GitHub.

## Release a version

1. Bump the version. It is written out in `desktop/package.json` (and `desktop/package-lock.json`) and in
   the `expect` list in `.github/workflows/desktop-build.yml` (a name left at the old version fails its
   "Verify" step). `.forgejo/workflows/release.yml` checks the tag is `desktop/package.json`'s version. `sbom.spdx.json` carries the version from `desktop/package.json`, so rewrite it with
   `node tools/make-sbom.mjs` (every build runs `node tools/make-sbom.mjs --check` first).
2. Tag and push to Forgejo:
   ```bash
   git tag vX.Y.Z && git push origin vX.Y.Z
   ```
   `plan` makes the Forgejo release (a pre-release when the tag has a hyphen, e.g. `v1.4.0-rc1`), then
   `linux` and `macos` run in parallel and attach their files. While the Mac's runner is offline,
   `macos` waits in Forgejo and the Linux files are attached already. See the runs with
   `git/ci runs Carino-DICOM-Editor` (git/ci is in carino/beelink).
3. Build a tag's files again: `git/ci run Carino-DICOM-Editor release.yml tag=vX.Y.Z` (without `tag`: a
   testing build of `main`), or re-run the tag's run from its page in Forgejo. A re-run replaces files with
   the same name.
4. Publish to GitHub: Forgejo → Carino-DICOM-Editor → Actions → **publish** → Run workflow on the default
   branch, with **release** `vX.Y.Z` (`.forgejo/workflows/publish.yml`). It pushes the tag to GitHub (never
   forced) and creates or updates the GitHub release from the Forgejo one: name, notes, pre-release flag and
   every file. Pushing a tag to Forgejo publishes nothing by itself. With **release** empty it pushes the
   default branch only.
5. The tag reaching GitHub starts `.github/workflows/desktop-build.yml` there: it builds both Windows
   installers, and its `release` job uploads them to the same GitHub release with `--clobber` (or creates the
   release, `--prerelease` for a hyphenated tag and `--latest` otherwise, if it gets there before Forgejo's
   publish). Run by hand from GitHub's Actions tab (`workflow_dispatch`), it only builds artifacts.

CI: `.forgejo/workflows/ci.yml` runs on every branch pushed to Forgejo, on the Beelink (`docker`,
node:22-bookworm): `node tools/make-sbom.mjs --check` and `node --test tests/node/*.test.mjs`. The browser
suites (`tests/run.sh`, headless Chromium) are run by hand. GitHub has no CI for this repo.

## Build by hand

Builds for others come from Forgejo's runners only (and GitHub for Windows). Build on your own computer only
to test. Each OS builds every architecture for itself (there is no engine to freeze), but not the other
OSes' installers.

The web version needs no build: serve the repository root over HTTP (`python3 -m http.server`, then
<http://localhost:8000>); from `file://` dcmjs does not load. The desktop app in dev mode:
`cd desktop && npm install && npm start`.

Prerequisites for every platform: Node 20+ (the Beelink builds with 22, GitHub with 20). electron-builder
(`^24.13.3` in `desktop/package.json`) downloads the prebuilt Electron for each target. Output lands in
`desktop/dist/`. Give the arch flags: with none, only the machine's own architecture is built.

```bash
node tools/make-sbom.mjs --check     # from the repo root, as every build does first
cd desktop && npm install
```

### Linux (x86-64)

Also `rpmbuild` for the `.rpm`; electron-builder brings fpm and appimagetool. Fedora (in a toolbox on an
Atomic desktop): `sudo dnf install nodejs nodejs-npm rpm-build` (`fuse-libs` to run the AppImage). Debian 13:
`sudo apt install nodejs npm rpm` (`libfuse2t64` to run the AppImage, `libfuse2` on Debian 12); Ubuntu
24.04's Node is 18, so take Node 20+ from nodejs.org.

```bash
npx --no-install electron-builder --linux --publish never --x64 --arm64
```

### Linux (Arm64)

Built by the same command as x86-64, on an x86-64 machine: electron-builder cross-builds the arm64
AppImage, `.rpm` and `.deb`.

### Windows

On Windows, Node from `winget install --id OpenJS.NodeJS.LTS`. One run per architecture: nsis given both
arches in one run makes a single installer carrying both payloads (162 MB in 1.2.0 against about 80 MB for
one).

```powershell
npx --no-install electron-builder --publish never --win --x64
npx --no-install electron-builder --publish never --win --arm64
```

### macOS

Homebrew only: `brew install node`. On Apple silicon both architectures build in one run (the Intel ones
cross-build):

```bash
npx --no-install electron-builder --mac --publish never --x64 --arm64
```

Check the bundle as the release does:
`codesign --verify --deep --strict --verbose=2 desktop/dist/mac-arm64/Carino-DICOM-Editor.app`.

## Notes

- **Signing:** builds are unsigned unless these secrets are set: `CSC_LINK`, `CSC_KEY_PASSWORD` (a `.p12`,
  base64; macOS and Windows) and `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID` (notarization,
  `desktop/build/notarize.js`). On Forgejo they are carino org secrets (used by `macos`); on GitHub,
  repository secrets (used by `desktop-build.yml`). Only non-empty ones are passed on: an empty `CSC_LINK`
  makes electron-builder fail instead of building unsigned. unknown: whether any of them are set today.
- **Unsigned macOS app:** `desktop/build/adhoc-sign.js` ad-hoc signs the bundle so it runs on Apple silicon;
  the first launch of a downloaded copy still needs System Settings → Privacy & Security → **Open Anyway**.
  (The README's "right-click → Open" is the older advice.) The `macos` job checks both apps' icons and
  `codesign --verify --strict`, and starts the arm64 app, before attaching.
- **Icons:** the `linux` job checks the hicolor icon, `Icon=` and `StartupWMClass` in each `.deb`/`.rpm`, the
  `desktopName` in each `app.asar` and the AppImage's `.DirIcon`; GitHub's Windows leg checks that the `.exe`
  carries the app's icon and not Electron's. A mismatch between `productName`, `StartupWMClass` and
  `desktopName` gives a generic dock icon with every file in place.
- **File names** come from the explicit `artifactName` patterns in `desktop/package.json` plus
  electron-builder's per-format spelling: x64 is `x86_64` for AppImage and rpm, `amd64` for deb; arm64 is
  `aarch64` for rpm only.
- **Packaged web files** are the `extraResources` list in `desktop/package.json` (`index.html`, `app.css`,
  `js/`, `vendor/`, `fonts/`, `tests/dicom-forge.js`, ...): a new top-level file the page loads has to be
  added there.
- The same web tree is vendored into Carino DICOM (`pacs/web/editor/`), which folds this repo's
  `sbom.spdx.json` into its own.
