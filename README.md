# MealKit-Releases

Downloads for [MealKit](https://github.com/MealKit-Engine/MealKit): the engine, MkManager and the tools (MkAudio, MkRender, MkUI, MkQA, MkFx, MealKit-MCP), for Windows x64 and Linux x64. The builds are attached to this repository's [Releases](../../releases); `index.json` is the list MkManager reads.

The newest version is on the [Releases](../../releases) page; most people start with MkManager from the [download page](https://mealkit-engine.github.io/download/), which installs the rest.

## Making a release

Actions > **Release** > Run workflow.

- `publish` off (default): builds every package and keeps them as workflow artifacts.
- `publish` on: also creates the release `v<engine VERSION>` and updates `index.json`. An existing version is never overwritten.
  It stops when the newest macOS run on `main` of the engine, MkManager, MkKit, MealKit-Contract or a tool isn't green, since pull requests don't wait for a Mac. `ignore_macos` publishes anyway.
- The engine's changelog entries are collected first: `tools/changelog.ps1` in MealKit, in the pull request that raises `VERSION`.

The Linux packages are built on Ubuntu 24.04, so they need its glibc or newer.
