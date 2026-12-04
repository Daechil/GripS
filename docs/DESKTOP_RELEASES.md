# Desktop releases and the update check

How a desktop build gets its version, how its files are named on the releases page, and how the
app finds out a newer one exists. GripS releases the desktop app for Windows only; macOS and
Linux packages are no longer built.

## 1. One version, stamped from one place

- The version is a plain string such as `1.8` or `1.8-beta1`. No leading `v`.
- `desktopApp/build.gradle.kts` reads it from `-Playa.version=...` and falls back to a default
  (`appVersion`). CI passes the tag with the `v` removed (`v1.8` becomes `1.8`).
- The app reads the same value at runtime from the `laya.version` system property. It is baked
  into every package by `jvmArgs("-Dlaya.version=$appVersion")` in the `compose.desktop`
  block of `desktopApp/build.gradle.kts`, which covers the exe, the msi and the portable zip.
  Do not remove that line, and do not
  add a separate launcher that skips it: the app would then report the hardcoded fallback and the
  update check would compare against the wrong version.
- A pre-release version carries a suffix after a dash: `1.8-beta1`. The update check treats
  `1.8-beta1` as older than `1.8`, and `1.8` as older than `1.9`.

## 2. The installer's own version is numeric

Installer formats reject `-beta1`, so `nativePackageVersion` in `desktopApp/build.gradle.kts`
builds a separate numeric one: `major.minor.desktopVersionCode`, for example `1.8.26`.

- Bump `desktopVersionCode` for **every** build you publish, betas included. Windows only
  upgrades in place when the numeric version goes up; the same number is treated as "already
  installed".
- Do not hand-edit package versions anywhere else.
- Never change the Windows `upgradeUuid`, or installs stop upgrading in place.

## 3. File names on the releases page

The release workflow (`.github/workflows/release.yml`) renames build output to these exact
patterns, where `<v>` is the version from section 1:

| Platform | File |
|---|---|
| Windows | `GripS-<v>-windows-x64-setup.exe` (what the update check downloads) |
| Windows | `GripS-<v>-windows-x64.msi` |
| Windows | `GripS-<v>-windows-x64-portable.zip` |

Rules:

- Keep the platform tail exactly as above. The update check matches on the ending
  (`-windows-x64-setup.exe`), not on the version, so a rename here silently breaks it.
- Upload files to the release, do not rely on the generated source archives.

## 4. How the app finds an update

`desktopApp/src/main/kotlin/com/music/laya/desktop/DesktopUpdateChecker.kt`, shown as a dialog
from `LayaDesktopApp` in `DesktopApp.kt`:

1. At launch it calls `GET https://api.github.com/repos/Daechil/GripS/releases/latest`.
2. It strips the `v` from `tag_name` and compares it with `laya.version` (numeric, dot by dot;
   a `-beta` current version is older than the same release).
3. If newer, it picks the asset for the running OS and shows "Update available" with Download and
   Later. Download opens the asset URL in the browser. If no asset matches it opens the release
   page instead. Nothing is installed automatically.
4. Network and parse errors are swallowed. No internet means no dialog.

What this means for releasing:

- GitHub's "latest" ignores **drafts and pre-releases**. A release only prompts users once it is
  published as a normal release. Mark betas as pre-release so they never prompt anyone.
- The git tag must be `v<version>` (`v1.8`). The workflow also accepts only `v*.*.*`; for a
  two-part version like `v1.8` use the manual `workflow_dispatch` with `version` filled in, or
  tag `v1.8.0` and make sure the tag and the stamped version agree.
- The Windows files and the Android APKs share one release, because there is only one "latest".

## 5. Quick manual test of the check

Run an old build with the version forced low, against the real latest release:

```bash
./gradlew :desktopApp:run -Playa.version=0.1
```

The dialog should appear. Run it with the current published version and it should not.
