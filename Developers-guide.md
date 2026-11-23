# Developers Guide

Everything you need to build, debug and contribute to QuickEvent in one place. The guide reflects QuickEvent 3.9 (Qt 6).

| Section | |
|---|---|
| [Repository structure](#repository-structure) | where to find what |
| [Building](#building) | [Linux](#linux) · [Windows](#windows) · [macOS](#macos) · [Qt Creator](#running-from-qt-creator) |
| [Code style](#code-style) | naming, tabs, linters |
| [Versioning](#versioning) | app version vs. event data version |
| [Debugging and logs](#debugging-and-logs) | application log, `crash.log`, command line options |
| [Qt styles and themes](#qt-styles-and-themes) | `-style`, dark theme, style sheets |
| [Reports](#reports) | XML report templates (`.qrep`), Typst awards |
| [Translations](#translations) | Weblate, `.ts` files |
| [QxSql API](#qxsql-api) | SQL access over SHV RPC |
| [Continuous integration](#continuous-integration) | GitHub Actions workflows |
| [Contributing](#contributing) | workflow for pull requests |
| [Documentation and wiki](#documentation-and-wiki) | where the docs live |

---

## Repository structure

Source code: https://github.com/Quick-Box/quickevent

| Directory | Content |
|---|---|
| `libqf/libqfcore` | core library – CLI options, logging helpers, SQL (`QxSql`), utils |
| `libqf/libqfgui` | GUI framework – main window, plugins, models, table views, report processor (`src/reports`) |
| `libquickevent/libquickeventcore` | orienteering domain code – SI ids, times (`TimeMs`), start list / results exporters (HTML, IOF XML) |
| `libquickevent/libquickeventgui` | shared QuickEvent GUI widgets |
| `libsiut` | SPORTident communication – serial and Bluetooth readers, card and punch data |
| `quickevent/app/quickevent` | the QuickEvent application: `src` (main window, Award Designer), `plugins`, `style`, translations |
| `quickevent/app/quickevent/plugins` | application modules: `Core`, `Event`, `Competitors`, `Classes`, `Runs`, `Relays`, `CardReader`, `Receipts`, `Oris`, `Speaker`, plus `shared` (common report parts) |
| `quickshow` | [QuickShow](QuickShow-Users-Guide) – start lists / results on a big screen |
| `quickhttpd` | [QuickHttpd](quickhttpd-Users-Guide) – start lists / results as HTML pages over HTTP |
| `tools/qsqlmon` | qsqlmon – simple SQL client for SQLite / PostgreSQL |
| `tools/quickhtml` | Python generator of HTML exports (see its `README.md`) |
| `tools/ob-radio`, `tools/m5stack-ob-radio` | radio control hardware experiments |
| `doc` | developer documentation as an [mdBook](https://rust-lang.github.io/mdBook/) (reports, QxSql API, privacy policy) |
| `3rdparty` | git submodules `necrolog` (logging) and `libshv` (SHV RPC) |
| `quickevent/quickevent.iss`, `debian` | Windows installer (Inno Setup) and Debian packaging |

Each plugin follows the same layout: `src/` (C++), `reports/` (report templates, if any), `images/` and a `.qrc` file.

The event database schema is defined in C++ in `plugins/Event/src/dbschema.cpp` (the old QML schema was removed).

## Building

QuickEvent is a CMake project. Requirements:

- CMake ≥ 3.18.4, a C++20 compiler
- Qt 6 (CI uses **Qt 6.11.3**) with modules `Qt Serial Port`, `Qt Multimedia` and `Qt Connectivity` (Bluetooth). With `-DQF_WITH_LIBSHV=ON` (used by CI) also `Qt WebSockets` and `Qt Network Authorization`.
- PostgreSQL client library (`libpq`) for the `QPSQL` SQL driver
- git submodules: `git submodule update --init --recursive`
- optional: [Typst](https://typst.app/) binary (CI bundles v0.15.0) on `PATH` or next to the executable – needed only to print award diplomas

Useful CMake options:

| Option | Meaning |
|---|---|
| `-DQF_WITH_LIBSHV=ON` | build with libshv (SHV RPC, needed for some services); default `OFF` |
| `-DBUILD_TESTING=OFF` | do not build tests (CI setting) |
| `-DCOMMIT_SHA=<sha>` | commit id shown in the crash report |
| `-DQF_LIB_ONLY=ON` / `-DQF_QSQLMON_ONLY=ON` | build only libqf / only libqf + qsqlmon |

A build produces `quickevent`, `quickshow`, `quickhttpd` and `qsqlmon`. Compiled translations (`.qm`) are written to `translations/` next to the `quickevent` executable already at build time.

### Linux

```sh
git clone https://github.com/Quick-Box/quickevent.git
cd quickevent
git submodule update --init --recursive
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_PREFIX_PATH=/path/to/Qt/6.11.3/gcc_64
cmake --build build
cmake --install build --prefix /path/to/install/qe3
```

To use a SI reader and a character receipt printer, add yourself to the `dialout` and `lp` groups (see [Installation](Installation)).

### Windows

Builds target x86_64 using MinGW (as the `installer.yml` workflow). They run natively on x64 and via emulation on Windows ARM. CI also builds an MSVC variant – the MinGW Qt has only a dummy Bluetooth backend (no BLE card readers), the MSVC Qt has the real one.

#### Tools to install

1. **Qt 6.11.x** (includes MinGW and CMake)
   - Qt Online Installer: https://www.qt.io/download-qt-installer
   - Component `Qt 6.11.x → MinGW 64-bit` (`win64_mingw`)
   - Additional libraries: `Qt Serial Port`, `Qt Multimedia`, `Qt Connectivity`; for `QF_WITH_LIBSHV=ON` also `Qt WebSockets`, `Qt Network Authorization`
   - Under **Tools**: `MinGW 13.1.0 64-bit` and `CMake` (checked by default)
   - Note your Qt install root (e.g. `C:\Qt`)

   > [!NOTE]
   > Qt bundles the correct MinGW variant (msvcrt, not ucrt) under `Tools\<mingw>\`. No separate MinGW install is needed.

2. **PostgreSQL 17 – x86-64 build** (for `libpq` headers at build time and DLLs at runtime)
   - Chocolatey (delivers x64): `choco install postgresql17 -y`
   - or the **Windows x86-64** installer from https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

3. **OpenSSL 3.x – x86-64 build** (runtime SSL for Qt network)
   - Chocolatey: `choco install openssl.light --version=3.1.4 -y`
   - or **Win64 OpenSSL** (not Win ARM64) from https://slproweb.com/products/Win32OpenSSL.html

> [!WARNING]
> **Windows ARM:** do not use `winget` for PostgreSQL and OpenSSL – it may install ARM64 builds, which cannot be loaded by the x86_64 binary. Use Chocolatey or the explicit x86-64 installers.

#### Build commands (PowerShell)

```powershell
$QT_ROOT = "C:\Qt"            # your Qt install root
$QT_VER  = "6.11.3"           # installed Qt version
$MINGW_VER = "mingw1310_64"   # MinGW folder under $QT_ROOT\Tools
$QUICKBOX_ROOT = $PWD         # repository root
```

One-time PATH setup (restart PowerShell afterwards):

```powershell
$p = [Environment]::GetEnvironmentVariable("PATH", "User")
[Environment]::SetEnvironmentVariable("PATH",
  "$p;$QT_ROOT\Tools\CMake_64\bin;$QT_ROOT\Tools\$MINGW_VER\bin",
  "User")
```

Configure, build and install:

```powershell
$env:CC  = "$QT_ROOT\Tools\$MINGW_VER\bin\gcc.exe"
$env:CXX = "$QT_ROOT\Tools\$MINGW_VER\bin\g++.exe"

cmake `
  -S "$QUICKBOX_ROOT" `
  -B "$QUICKBOX_ROOT\build" `
  -G "MinGW Makefiles" `
  -DCMAKE_BUILD_TYPE=Release `
  "-DCMAKE_PREFIX_PATH=$QT_ROOT\$QT_VER\mingw_64" `
  -DCMAKE_INSTALL_PREFIX="$QUICKBOX_ROOT\install" `
  -DMINGW=ON `
  -DBUILD_TESTING=OFF

cmake --build "$QUICKBOX_ROOT\build" --parallel
cmake --install "$QUICKBOX_ROOT\build"
```

#### Bundle runtime dependencies

```powershell
$PG_BIN = "C:\Program Files\PostgreSQL\17\bin"
$SSL_DIR = "C:\Program Files\OpenSSL"   # path may differ by OpenSSL install

# Qt DLLs and plugins
& "$QT_ROOT\$QT_VER\mingw_64\bin\windeployqt.exe" `
  -serialport -multimedia `
  "$QUICKBOX_ROOT\install\bin\quickevent.exe"

# MinGW runtime
Copy-Item `
  "$QT_ROOT\Tools\$MINGW_VER\bin\libstdc++-6.dll", `
  "$QT_ROOT\Tools\$MINGW_VER\bin\libgcc_s_seh-1.dll", `
  "$QT_ROOT\Tools\$MINGW_VER\bin\libwinpthread-1.dll" `
  "$QUICKBOX_ROOT\install\bin\"

# PostgreSQL runtime
Copy-Item `
  "$PG_BIN\libiconv-2.dll", "$PG_BIN\libintl-9.dll", `
  "$PG_BIN\liblz4.dll", "$PG_BIN\zlib1.dll", "$PG_BIN\libpq.dll" `
  "$QUICKBOX_ROOT\install\bin\"

# OpenSSL runtime
Copy-Item "$SSL_DIR\libssl-3-x64.dll", "$SSL_DIR\libcrypto-3-x64.dll" `
  "$QUICKBOX_ROOT\install\bin\"
```

> [!TIP]
> Older PostgreSQL builds need `libwinpthread-1.dll` for `libintl-9.dll`; the MinGW build already has its own copy. If connecting to PostgreSQL fails with *driver not loaded*, a DLL is missing – check that all DLLs above are next to `quickevent.exe` (CI verifies this by loading `sqldrivers\qsqlpsql.dll` with a clean `PATH`).

Run `install\bin\quickevent.exe`. It should start without missing DLL errors; connect to SQLite or PostgreSQL and open an event to verify Qt SQL end-to-end.

The repository also contains `README_WINDOWS.md` with the same steps.

### macOS

Follows the `macos.yml` workflow (arm64 on `macos-15`, x86_64 on `macos-15-intel`):

```sh
brew install ninja create-dmg
git submodule update --init --recursive
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DUSE_QT6=ON \
      -DCMAKE_PREFIX_PATH=/path/to/Qt/6.11.3/macos -DCMAKE_INSTALL_PREFIX=$PWD/install
cmake --build build --parallel "$(sysctl -n hw.ncpu)"
cmake --install build
```

- The PostgreSQL SQL driver is not part of the Qt installation: `brew install qt-postgresql` and copy `libqsqlpsql.dylib` into `quickevent.app/Contents/PlugIns/sqldrivers/`.
- `macdeployqt` bundles Qt into `quickevent.app`; see `tools/macos-bundle-fix.sh` and the workflow for the details.
- On macOS QuickEvent always uses the Fusion style and the in-window menu bar.

### Running from Qt Creator

When QuickEvent is run from Qt Creator (Linux), create symlinks so the build-tree executable finds the installed resources:

1. Build and install manually (`cmake --install …`) as described above, e.g. to `/tmp/qe3`.
2. Open `CMakeLists.txt` as a project in Qt Creator, configure and build.
3. Create symlinks into the manual installation, for example:

```sh
cd <qtc-build-dir>/quickevent/app/quickevent
ln -s /tmp/qe3/bin/translations translations
```

> [!NOTE]
> Report templates are compiled into the binary as Qt resources, QML modules are no longer used.

## Code style

1. Class names in `CamelCase` starting with a capital letter, e.g. `SomeClass`.
2. Method names in `lowerCamelCase` starting with a small letter, e.g. `someFunction(int first_param)`.
3. Class members `m_camelCase`, e.g. `m_someMember`.
4. Local variables and function parameters in `snake_case`, e.g. `int max_count`.
5. File names in small letters, e.g. `someclass.cpp`.
6. Use **TABS** for indentation (the repository ships `.zed/settings.json` with `hard_tabs`).
7. The rest follows the [Qt coding style](https://wiki.qt.io/Qt_Coding_Style).

Pull requests are checked by `clang-tidy` (`.clang-tidy`, warnings are errors) and `clazy` in the [Lint](#continuous-integration) workflow – run them locally before pushing if you can (`CMAKE_EXPORT_COMPILE_COMMANDS` is on, so `build/compile_commands.json` is available).

## Versioning

The version is `major.minor.patch`, defined in `quickevent/app/quickevent/src/appversion.h` (`APP_VERSION`).

- **major.minor** – change of the event database structure
- **patch** – code changes only

The event data version stored in each event is the app version with patch `0` (e.g. app `3.9.0` → data `3.9.0`):

- Opening an event with an **older** data version is refused with the message to convert it via `File → Import → Event (*.qbe)`.
- Opening an event created by a **newer** version shows a warning recommending to update QuickEvent.

So bump **minor** whenever you change the schema in `plugins/Event/src/dbschema.cpp`, otherwise bump **patch**.

## Debugging and logs

### Application log

`View → Application log` (`Ctrl+Shift+L`) opens the log panel at the bottom of the main window.

### Log file and crash report

QuickEvent writes the log of the running session to

| OS | Path |
|---|---|
| Windows | `C:\Users\<user>\AppData\Local\quickbox\quickevent\logs\crash.log` |
| Linux | `~/.local/share/quickbox/quickevent/logs/crash.log` |
| macOS | `~/Library/Application Support/quickbox/quickevent/logs/crash.log` |

(`QStandardPaths::AppLocalDataLocation` + `/logs/crash.log`; the exact path is printed in the log as `Log file:` at startup.)

The file is deleted on a clean exit. If it is found at the next start, the previous run did not exit correctly and QuickEvent shows a dialog with the log tail and buttons `Copy log to clipboard`, `Open log folder` and `Report issue on GitHub` – the last one opens a new issue prefilled with version, commit, OS, Qt version and the end of the log.

### Debug log to a file

The log is written to stderr. To get a full debug log (e.g. for a bug report), run QuickEvent with `-v` and redirect stderr to a file. The target directory must exist.

Windows (`cmd` or PowerShell, in the QuickEvent installation directory):

```bat
quickevent.exe -v 2> D:\temp\quickevent.log
```

Linux:

```sh
./quickevent-*-x86_64.AppImage -v 2> /tmp/quickevent.log
```

> [!NOTE]
> The former `--log-file` option no longer exists. Use the stderr redirect above instead.

### Command line options

`quickevent --help` prints all options:

| Option | Meaning |
|---|---|
| `--locale <name>` | UI language, e.g. `cs_CZ`, `en_US`; default `system` (otherwise the language chosen in the app) |
| `--font-scale <number>` | application font scale, default `1` (e.g. `1.25`) |
| `--config <name>`, `--config-dir <dir>` | load options from `<name>.conf` (default `quickevent.conf`) in `<dir>` (default the application directory) |
| `--abort-on-exception` | abort the application on exception (debugging) |
| `-v, --verbose [<pattern>]:[D\|I\|W\|E]` | log threshold for all files/topics, or only for those starting with `<pattern>`; `-v` alone = debug for everything |
| `--vi, --verbose-insensitive …` | same as `-v`, case-insensitive topic match |
| `--lfn, --log-long-file-names` | log full source file names |
| `-h, --help` | print help |

Example: `quickevent -v :D` or `quickevent -v cardreader:D`.

## Qt styles and themes

Any Qt style can be used via the standard Qt command line parameter ([style gallery](https://doc.qt.io/qt-6/gallery.html)):

```sh
quickevent -style fusion
```

- On macOS Fusion is always used.
- QuickEvent follows the system light/dark theme and loads `style/default.css` or `style/dark.css` (compiled in from `quickevent/app/quickevent/style`).

## Reports

QML reports were removed. All reports (start lists, results, receipts, …) are **XML templates** processed by `qf::gui::reports::XmlReportDocument` (`libqf/libqfgui/src/reports/processor`).

- Report files: `quickevent/app/quickevent/plugins/*/reports/`, shared parts (style sheet, header, footer) in `plugins/shared/reports/`.
- `.qrep` = report, `.qrepi` = include file (style sheets, headers, footers).
- XML schemas `qrep.xsd`, `qrepi.xsd` in `libqf/libqfgui/src/reports/schema/` – validate with `xmllint --noout --schema libqf/libqfgui/src/reports/schema/qrep.xsd report.qrep`.
- Main items: `Report`, `Frame`, `Band` (bound to a data table), `Detail` (one per row), `Para` (text), `Image`, `Break`. Text uses `{{field|filter}}` expressions and `'text'|tr` for translations.
- Default templates are embedded as Qt resources and extracted to a per-event report cache; users can override them and store them in the event database (`File → Settings → Reports`).

Full reference: [doc/src/quickevent/reports.md](https://github.com/Quick-Box/quickevent/blob/main/doc/src/quickevent/reports.md).

**Award diplomas** use [Typst](https://typst.app/) templates (`plugins/Runs/reports/awards/*.typ`, `plugins/Relays/reports/awards/*.typ`) and the built-in Award Designer (`quickevent/app/quickevent/src/awarddesigner`). User documentation: [Printing award diplomas](Printing-award-diplomas).

## Translations

Translations are managed on [Weblate](https://hosted.weblate.org/projects/quickbox/) – thanks to Michal Čihař and weblate.org for free hosting. Please translate there rather than editing `.ts` files by hand; Weblate commits the changes to the repository.

- Each component has `<name>-<locale>.ts` files (`quickevent/app/quickevent`, `libqf/*`, `libquickevent/*`, `libsiut`, `quickshow`, `tools/qsqlmon`). A new language is added just by adding a `.ts` file (CMake globs them).
- Source strings are **English** – always write `tr("English text")`.
- Update `.ts` files from sources with the CMake lupdate target (generated by `qt6_add_lupdate`), e.g. `cmake --build build --target update_translations` (or the per-target `<target>_lupdate`).
- Strings in XML reports (`'text'|tr`, `trn:'text'`) are extracted at configure time into a generated `report_translations.cpp` that lupdate scans; the translation context is the report file base name.

## QxSql API

QxSql is a simple SQL access API exposed over SHV RPC (raw query/exec and record CRUD for tables with an integer `id`). C++ implementation: `qf::core::sql::QxSqlApi` in `libqf/libqfcore/src/sql/qxsql.h`. Reference: [doc/src/quickevent/qxsqlapi.md](https://github.com/Quick-Box/quickevent/blob/main/doc/src/quickevent/qxsqlapi.md).

## Continuous integration

GitHub Actions in `.github/workflows` run on every push and pull request to `main`:

| Workflow | What it does |
|---|---|
| `installer.yml` | Windows build (MinGW `-mingw-no-bluetooth` and MSVC), bundles DLLs and Typst, checks that the PostgreSQL driver loads, creates the Inno Setup installer and a 7zip archive |
| `appimage.yml` | Linux AppImage (Ubuntu 22.04) |
| `macos.yml` | macOS DMG for arm64 and x86_64 |
| `lint.yml` | `clang-tidy` (warnings as errors) and `clazy` |
| `mdbook.yml` | builds the `doc` mdBook and deploys it to GitHub Pages (push to `main`) |

Build artifacts of the latest `main` are available on the [Actions page](https://github.com/Quick-Box/quickevent/actions?query=branch%3Amain) (GitHub login required). Shared steps are in `.github/actions` (`cmake`, `appimage`, `run-linter`).

## Contributing

1. Open an [issue](https://github.com/Quick-Box/quickevent/issues) first to discuss the change.
2. Fork the project and create a feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes – commit messages usually follow `feat: …`, `fix: …`, `chore: …`.
4. Push the branch and open a pull request against `main`.
5. Make sure the CI workflows (build and lint) pass.

QuickEvent is released under the [GNU GPL v2.0](https://github.com/Quick-Box/quickevent/blob/main/LICENSE) license.

## Documentation and wiki

- **Wiki** (this site) – user guides in Czech and English, and this developer guide. How the wiki is organized and how to maintain it is described in [doc/wiki/README.md](https://github.com/Quick-Box/quickevent/blob/main/doc/wiki/README.md).
- **`doc/`** – mdBook with technical reference (reports, QxSql API).
- Other open source orienteering software: [Other open source implementations](Other-open-source-implementations).
