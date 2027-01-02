# MealKit-Releases

Downloads for [MealKit Engine](https://github.com/MealKit-Engine/MealKit): the engine, MkManager and the tools (MkAudio, MkRender, MkUI, MkQA, MkFx, MealKit-MCP), for Windows x64 and Linux x64. The builds are attached to this repository's [Releases](../../releases); `index.json` is the list MkManager reads.

The newest version is on the [Releases](../../releases) page; most people start with MkManager from the [download page](https://mealkit-engine.github.io/download/), which installs the rest.

## Schedule

Dates in Korea time.

| When | What |
|---|---|
| 1st of each month | a preview |
| 15th of each month | the preview of the 1st becomes everyone's release, then a new preview |

The owner approved these in advance, as long as the Linux, Windows and Mac tests are green. A release outside this schedule, and version 1.0, each need the owner's yes. A preview with a serious fault is not released: a fixed preview goes out first.

## Making a release

Actions > **Release** > Run workflow, and pick `kind`:

- `preview`: builds and publishes `v<engine VERSION>` as a preview. MkManager offers it only to people who turned on Settings > "Get preview versions". It stops unless the newest Linux, Windows and Mac tests on `main` of every repository are green, and it never overwrites a version. Nothing is published either unless projects made with everyone's release and with the newest preview upgrade to the new engine, build and play their replays (the "upgrade" job, MealKit `tools/upgrade_test.ps1`, Linux).
- `pins` (with `preview` or `build`): tools to take at a tested commit instead of `main`, such as `MkRender=<full sha>`, when a tool's `main` already holds work for a later engine.
- `release`: makes the newest preview everyone's. Nothing is built.
- `build` (default): builds every package, runs the upgrade job and keeps the packages as workflow artifacts. Publishes nothing.

Before a preview the engine `VERSION` must be higher than the last one published. Afterwards tag the engine's version commit (MealKit `tag.yml`).

- `release-notes.md` is made from the engine's changelog and attached to the release; MkManager shows it under "What's new".
- With the repository secret `MEALKIT_INDEX_KEY` the index is signed. Make the key with `tools/release_index.ps1 -NewKey <file>` in MealKit and put the public key it prints into `$indexKeys` in MkManager's `scripts/install.ps1`; from that Manager on an index without a valid signature is refused, so keep a copy of the key somewhere safe. After an edit of `index.json` by hand, sign it again with `-Sign`.
- Waiting changelog entries (MealKit `docs/changelog/`) are part of the notes already; `tools/changelog.ps1` can collect them at any time.

The Linux packages are built on Ubuntu 24.04, so they need its glibc or newer.
