# Maintaining the repository manually

This repository has **no CI and no GitHub Actions workflows**. Everything that
would usually run automatically (builds, tests, releases, upstream syncs) is
done by hand on an Arch Linux machine running KDE Plasma 6 on Wayland. This
guide is the checklist for doing that.

For first-time setup and day-to-day use, see [README.md](README.md) and
[usage.md](usage.md). Guidance for AI coding agents is in [AGENTS.md](AGENTS.md).

## 1. One-time setup

```sh
git clone https://github.com/malik05051/mate-engine-linux-kayland-arch.git
cd mate-engine-linux-kayland-arch
./scripts/install-arch-deps.sh
./scripts/install-unity-editor.sh
```

Optional tools that make manual checks easier:

```sh
sudo pacman -S --needed shellcheck github-cli
```

Add the upstream Linux port as a second remote, so you can pull its fixes:

```sh
git remote add upstream https://github.com/Marksonthegamer/Mate-Engine-Linux-Port.git
git fetch upstream
```

Keep the ignored `Library/` folder between builds; deleting it forces Unity to
re-import every asset (slow).

## 2. Everyday branch workflow

1. Update `main`:
   ```sh
   git switch main
   git pull --ff-only origin main
   ```
2. Create a branch for the change:
   ```sh
   git switch -c fix/short-description
   ```
3. Make the change, then run the checks in [section 3](#3-the-manual-check-list).
4. Commit and push:
   ```sh
   git add -A
   git status            # make sure no Build/, Library/, logs or *.gguf slipped in
   git commit
   git push -u origin fix/short-description
   ```
5. Open a pull request on GitHub (website, or `gh pr create --fill`). In the
   description, list the checks from section 3 you ran and their results.
6. Review the diff on GitHub, then merge. Prefer **Squash and merge** for small
   changes and **Create a merge commit** for large or multi-author branches.
7. After merging, delete the branch and update locally:
   ```sh
   git switch main
   git pull --ff-only origin main
   git branch -d fix/short-description
   ```

Do not push directly to `main`. If you want GitHub to enforce that, enable a
branch protection rule (see [section 7](#7-github-settings-worth-turning-on)).

## 3. The manual check list

Because nothing runs on GitHub, run these yourself before merging. Pick the
rows that match what changed; run all of them before a release.

| Changed area | Command | Pass looks like |
| --- | --- | --- |
| Any shell script | `bash -n build.sh launch.sh scripts/*.sh` | No output |
| Any shell script (if installed) | `shellcheck build.sh launch.sh scripts/*.sh` | No new warnings |
| KWin observer script | `node tests/desktop-observer.test.cjs` | `Desktop observer: ... passed` |
| Presenter (`Native/WaylandPresenter`) | see below | `100% tests passed` |
| File-browser plugin | `./scripts/build-file-browser.sh` | `Installed audited StandaloneFileBrowser plugin` |
| Unity C# (sitting) | `WaylandSittingTests.Run` and `.RunHandler`, see below | Log ends without errors, exit code 0 |
| Anything user-facing | Full build and launch, see below | Avatar appears, transparent, draggable |

Presenter build and protocol test:

```sh
cmake -S Native/WaylandPresenter -B /tmp/matee-presenter-tests -DBUILD_TESTING=ON
cmake --build /tmp/matee-presenter-tests -j4
ctest --test-dir /tmp/matee-presenter-tests --output-on-failure
```

Unity batch tests (set `UNITY_EDITOR_PATH` first, e.g.
`~/.local/share/mate-engine/unity/6000.2.6f2/Editor/Unity`):

```sh
"$UNITY_EDITOR_PATH" -batchmode -quit -nographics -projectPath "$PWD" \
  -job-worker-count 4 -logFile /tmp/matee-sitting-tests.log \
  -executeMethod WaylandSittingTests.Run; echo "exit $?"
"$UNITY_EDITOR_PATH" -batchmode -quit -nographics -projectPath "$PWD" \
  -job-worker-count 4 -logFile /tmp/matee-sitting-handler-tests.log \
  -executeMethod WaylandSittingTests.RunHandler; echo "exit $?"
```

Full build and smoke test (from a Plasma Wayland session):

```sh
./build.sh ./Build
cd Build
env -u DISPLAY ./launch.sh -logFile "$PWD/Player.log"
grep -E 'Selected window backend|Wayland presenter capture|GfxDevice' Player.log
```

Expect `Selected window backend: wayland`. `build.sh` prints a warning if Unity
found no GPU; such a build must not be published. The interactive sitting
checks are in [Native/WaylandPresenter/VALIDATION.md](Native/WaylandPresenter/VALIDATION.md).

## 4. Making a release

1. Make sure `main` is up to date and every check in section 3 passes on it.
2. Build a clean player and a portable copy:
   ```sh
   rm -rf Build MateEngine-portable
   MATEENGINE_PORTABLE_PLUGIN=1 ./build.sh ./Build
   ./scripts/export-portable.sh ./Build ./MateEngine-portable
   ```
3. Test `MateEngine-portable` on a second Arch/KDE machine if you can
   (`cd MateEngine-portable && env -u DISPLAY ./launch.sh`).
4. Package it:
   ```sh
   tar -C . -czf MateEngine-vX.Y.Z-linux-x86_64.tar.gz MateEngine-portable
   sha256sum MateEngine-vX.Y.Z-linux-x86_64.tar.gz > MateEngine-vX.Y.Z-linux-x86_64.tar.gz.sha256
   ```
   Check that no `Player.log`, personal avatar, or `*.gguf` file is inside:
   `tar -tzf MateEngine-vX.Y.Z-linux-x86_64.tar.gz | less`.
5. Tag and push:
   ```sh
   git tag -a vX.Y.Z -m "Mate Engine native Wayland vX.Y.Z"
   git push origin vX.Y.Z
   ```
6. On GitHub, open **Releases > Draft a new release**, pick the tag, upload the
   `.tar.gz` and `.sha256` files, and write the notes: what changed, known
   issues, and the required Arch packages (`qt6-base qt6-wayland layer-shell-qt
   gtk3 libayatana-appindicator libpulse`). Or with the CLI:
   ```sh
   gh release create vX.Y.Z MateEngine-vX.Y.Z-linux-x86_64.tar.gz* --title "vX.Y.Z" --notes-file notes.md
   ```

Use [semantic versioning](https://semver.org/): bump the patch number for
fixes, the minor number for features.

## 5. Pulling changes from upstream

The fork tracks
[Mate-Engine-Linux-Port](https://github.com/Marksonthegamer/Mate-Engine-Linux-Port)
(`upstream/main`). Bring its changes in on a branch, never straight onto `main`:

```sh
git fetch upstream
git switch -c sync/upstream-YYYY-MM-DD main
git merge upstream/main
```

Expect conflicts in the files this fork rewrote: `build.sh`, `launch.sh`,
`scripts/`, `README.md`, `usage.md`, the Wayland and KWin code under
`Assets/MATE ENGINE - Scripts/APIs/`, and `.gitignore`. When resolving them:

- Keep this fork's Arch-native build. Do not bring back `flake.nix`,
  `flake.lock`, or calls to `nix`.
- Keep the Wayland presenter path; upstream's X11 code can stay but must not
  become the default.
- Resolve `.meta` files together with their assets.

Then run the full check list, push the branch, and open a pull request as usual.

## 6. Routine maintenance

**Arch package changes.** Arch is rolling, so a system update can break the
build (for example the `libxml2` 2.14 soname change that needed
`libxml2-legacy`). When that happens, fix `scripts/install-arch-deps.sh`, note
the symptom in the troubleshooting part of `usage.md`, and open a pull request.

**Updating the Unity Editor.** Only do this on purpose; it re-imports every
asset and can change serialized files. Change all of these together:

1. Open the project once in the new Editor so it updates
   `ProjectSettings/ProjectVersion.txt` and `Packages/packages-lock.json`.
2. In `scripts/install-unity-editor.sh`, update `version`, the download `url`
   (the changeset hash is in `ProjectVersion.txt`), and `sha256`:
   ```sh
   curl -fLO <new-url> && sha256sum Unity-<version>.tar.xz
   ```
3. Update the version in `build.sh` and in `README.md`, `usage.md`,
   `AGENTS.md`, and `Native/WaylandPresenter/VALIDATION.md`
   (`grep -rn 6000.2.6f2 --include=*.md --include=*.sh .`).
4. Run the full check list, including a full build.

**Housekeeping.**

- Delete merged branches on GitHub (**Branches** page) and locally.
- Close stale issues with a short note.
- Once a month, `git fetch upstream` and see whether a sync is worth doing.

## 7. GitHub settings worth turning on

These are optional and done in the repository's **Settings** on github.com:

- **Branches > Add branch protection rule** for `main`: require a pull request
  before merging. (Do not require status checks: there are none.)
- **General > Pull Requests**: enable *Automatically delete head branches*.
- **Security > Private vulnerability reporting**: enable, so reports do not
  arrive as public issues.

## 8. Adding automation later

If you later want GitHub Actions, start with checks that run on GitHub's
Ubuntu runners without Unity or a GPU: `bash -n` / `shellcheck` on the scripts,
`node tests/desktop-observer.test.cjs`, and the presenter CMake build and
`ctest` inside an `archlinux:latest` container (install `qt6-base qt6-wayland
layer-shell-qt cmake base-devel`). A Unity build in CI needs a Unity license
secret and a GPU-less build, which produces a broken splash screen, so keep
player builds manual. When you add a workflow, update section 3 to say which
checks now run automatically.
