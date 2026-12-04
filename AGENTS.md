# AGENTS.md

Guidance for AI coding agents working in this repository. Humans should start
with [README.md](README.md), [usage.md](usage.md), and
[MAINTAINING.md](MAINTAINING.md).

## What this project is

A fork of Mate Engine (a Unity desktop companion) that runs natively on
**KDE Plasma 6 / KWin under Wayland**, built and run on **Arch Linux** with
system packages. There is no Nix, Flatpak, Docker, or CI build: everything runs
on the developer's Arch machine.

- The **Unity player** (C#, Unity `6000.2.6f2`) renders the avatar.
- A native **Qt 6 presenter** (`Native/WaylandPresenter`, C++20, CMake, links
  `layer-shell-qt`) shows Unity's frames in a transparent layer-shell surface
  and forwards input back to Unity.
- A **KWin script** (`Assets/MATE ENGINE - Scripts/APIs/Resources/MateeDesktopObserver.txt`)
  reports desktop windows and panels over D-Bus for window sitting.
- A small **GTK3 C plugin** (`Plugins/StandaloneFileBrowser`) provides file
  dialogs.

X11, XWayland, and compositors other than KWin are out of scope. Do not add
fallbacks for them unless asked.

## Repository map

| Path | Contents |
| --- | --- |
| `build.sh` | Full build: file-browser plugin, Unity batch build, presenter packaging |
| `launch.sh` | Runtime launcher; copied next to the player. Starts presenter + player |
| `scripts/install-arch-deps.sh` | `pacman` dependency list (the single source of truth for packages) |
| `scripts/install-unity-editor.sh` | Downloads and SHA-256-verifies the pinned Unity Editor |
| `scripts/build-wayland-presenter.sh` | CMake build of the presenter into `Native/WaylandPresenter/build` |
| `scripts/package-build.sh` | Builds the presenter and copies it into a player build directory |
| `scripts/build-file-browser.sh` | Builds `libStandaloneFileBrowser.so` into `Assets/.../Plugins/Linux/x86_64` |
| `scripts/prepare-llamalib.sh` | Keeps LLMUnity from re-downloading LlamaLib during builds |
| `scripts/export-portable.sh` | Copies a finished build into a new, shareable directory |
| `Assets/Editor/CliBuilder.cs` | Batch-mode build entry point (`CliBuilder.Build`) and Editor menu |
| `Assets/Editor/WaylandSittingTests.cs` | Unity batch-mode tests for window sitting |
| `Assets/MATE ENGINE - Scripts/APIs/` | Wayland bridge (`WaylandFrameBridge.cs`, `MateeInput.cs`), KWin integration (`KWinManager.cs`, `WindowManager.cs`) |
| `Assets/MATE ENGINE - Scripts/AvatarControls/` | Automatic avatar-control scanner and UI |
| `Native/WaylandPresenter/` | Presenter source, frame protocol, protocol test, docs |
| `Plugins/kdotool-main/` | Vendored kdotool (Rust): the KWin-scripting-over-D-Bus approach `KWinManager.cs` follows, plus `WindowGeometry.cs` |
| `tests/` | Node observer test and an optional live KDE presenter test |
| `install.sh` | Empty placeholder; not used by any script |

`Library/`, `Build/`, `Temp/`, `Logs/`, `UserSettings/`, and the built
file-browser plugin are generated and ignored. Never commit them.

## Environment setup (Arch Linux)

```sh
./scripts/install-arch-deps.sh      # sudo pacman -S --needed ...
./scripts/install-unity-editor.sh   # ~4 GiB, installs to ~/.local/share/mate-engine/unity
```

`build.sh` finds the Editor in this order: `UNITY_EDITOR_PATH`, `unity` on
`PATH`, `~/.local/share/mate-engine/unity/6000.2.6f2/Editor/Unity`, then Unity
Hub's `~/Unity/Hub/Editor/6000.2.6f2/Editor/Unity`.

If you need a new system dependency, add it to `scripts/install-arch-deps.sh`
(official repos only; note AUR-only tools in the docs instead) and mention it in
`usage.md`. Do not introduce Nix, Docker, or language-level package managers
for system libraries.

## Build, run, test

Full build (needs a graphical session and GPU; takes minutes):

```sh
./build.sh ./Build
cd Build && env -u DISPLAY ./launch.sh
```

Fast checks that do **not** need Unity or a display. Run these after any
change in the matching area:

```sh
# KWin observer script (Node 18+)
node tests/desktop-observer.test.cjs

# Presenter build + protocol test
cmake -S Native/WaylandPresenter -B /tmp/matee-presenter-tests -DBUILD_TESTING=ON
cmake --build /tmp/matee-presenter-tests -j4
ctest --test-dir /tmp/matee-presenter-tests --output-on-failure

# File-browser plugin
./scripts/build-file-browser.sh

# Shell scripts
bash -n build.sh launch.sh scripts/*.sh
shellcheck build.sh launch.sh scripts/*.sh   # if installed
```

Unity tests (need the Editor; can run headless):

```sh
"$UNITY_EDITOR_PATH" -batchmode -quit -nographics -projectPath "$PWD" \
  -job-worker-count 4 -logFile /tmp/matee-sitting-tests.log \
  -executeMethod WaylandSittingTests.Run
"$UNITY_EDITOR_PATH" -batchmode -quit -nographics -projectPath "$PWD" \
  -job-worker-count 4 -logFile /tmp/matee-sitting-handler-tests.log \
  -executeMethod WaylandSittingTests.RunHandler
```

Useful build switches: `MATEENGINE_BUILD_HEADLESS=1` (no GPU; never publish the
result), `MATEENGINE_SKIP_FILE_BROWSER_BUILD=1`, `MATEENGINE_SKIP_PRESENTER_BUILD=1`,
`MATEENGINE_JOB_WORKER_COUNT=N`, `MATEENGINE_BUILD_LOG=path`. The Unity log is
`Library/Logs/cli-build.log` by default.

If you work in a cloud or CI container that is not Arch, you usually cannot run
Unity, Qt, or GTK builds. Say so in your report instead of claiming a build
passed, and run the checks that do work (Node test, `bash -n`).

## Conventions

- **Shell:** `#!/usr/bin/env bash`, `set -euo pipefail`, quote every expansion,
  use `--` before paths, print errors with `printf ... >&2`, and exit non-zero on
  failure. Resolve paths from `script_dir` rather than the caller's working
  directory. Keep scripts runnable from any directory.
- **C#:** match the surrounding Unity code. Log runtime errors with the existing
  `ShowError`/formatted `Console.WriteLine` helpers (see `WindowManager.cs`)
  rather than `Debug.LogError`.
- **C++ presenter:** C++20, Qt 6 Gui only, warnings `-Wall -Wextra -Wpedantic`
  must stay clean. Keep `FrameProtocol.h` in sync with `WaylandFrameBridge.cs`
  and `MateeInput.cs`; a protocol change needs both sides plus `protocol-test.cpp`.
- **KWin script:** `MateeDesktopObserver.txt` is a template with `__BUS__`,
  `__EPOCH__`, `__PID__`, and `__PRESENTER_PID__` placeholders. Update
  `tests/desktop-observer.test.cjs` with any behavior change.
- **Unity assets:** every asset has a `.meta` file; add, move, or delete them
  together. Do not hand-edit scenes or prefabs unless required; prefer code.
- **Pinned versions:** the Unity version appears in
  `ProjectSettings/ProjectVersion.txt`, `scripts/install-unity-editor.sh` (URL,
  hash), `build.sh`, and the docs. Change all of them together, and only when asked.
- **Docs:** user-facing behavior changes belong in `README.md` and/or
  `usage.md`; presenter details in `Native/WaylandPresenter/README.md`; sitting
  checks in `Native/WaylandPresenter/VALIDATION.md`.

## Git and pull requests

- Default branch is `main`. Work on a feature branch and open a pull request;
  do not push directly to `main`.
- Write clear commit messages: a short imperative subject, then a body
  explaining why.
- Keep pull requests focused. Describe what you ran (and what you could not run)
  in the PR body.
- Never commit generated files, player builds, model weights (`*.gguf`), local
  test avatars, logs, or secrets.
- Respect the MateEngine Pro License and third-party licenses in
  `Third Party Licenses/`; do not remove notices.

See [MAINTAINING.md](MAINTAINING.md) for the manual release, upstream-sync, and
review workflow.
