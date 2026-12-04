# GripS Desktop

GripS has a Kotlin Multiplatform shared module and a Compose Multiplatform
desktop application. Desktop uses the JVM target, which is the supported Compose
Multiplatform desktop model.

GripS ships the desktop app for **Windows only**. The code still runs from source
on macOS and Linux for development (`./gradlew :desktopApp:run`), but no macOS or
Linux packages are built or released.

The desktop target uses Java 21.

On Windows, use a Java 21 shell or install and select a Java 21 JDK before
running `gradlew.bat :desktopApp:run`.

## Installing a release

Every download on the [releases page](https://github.com/Daechil/GripS/releases) carries its own Java
runtime, the FFmpeg and ONNX natives, the Automix analyser and its models.
Nothing else has to be installed first — no JDK, no codec pack.

| Platform | Download | Notes |
|---|---|---|
| Windows | `GripS-<version>-windows-x64-setup.exe` | The ordinary installer. Installs for the current user, so it never asks for an administrator. |
| Windows | `GripS-<version>-windows-x64.msi` | The same thing for anyone who deploys by MSI. |
| Windows | `GripS-<version>-windows-x64-portable.zip` | Unzip anywhere and run `GripS.exe`. Writes nothing outside the folder. |

**Windows and the Visual C++ runtime.** The Automix analyser is linked against a
static C runtime, so on almost every machine there is nothing to install. If
GripS starts but Automix never analyses anything, install the
[Microsoft Visual C++ 2015–2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)
and restart it — that is the one dependency the bundled runtime cannot carry
itself, because Windows expects it to be a system component.

## Building the packages yourself

jpackage builds the Windows installers with Windows' own tooling, so they are
built on Windows. This is what CI does; see
[`.github/workflows/release.yml`](.github/workflows/release.yml).

On Windows — [WiX Toolset 3](https://github.com/wixtoolset/wix3/releases) must
be on `PATH`, which is what jpackage builds both the `.exe` and the `.msi` with:

```bat
gradlew.bat :desktopApp:packageExe
gradlew.bat :desktopApp:packageMsi

REM The portable build is the app image, zipped.
gradlew.bat :desktopApp:createDistributable
```

Pass `-Playa.version=1.2.3` to stamp a version other than the one in
`desktopApp/build.gradle.kts`; a release build takes it from the tag.
