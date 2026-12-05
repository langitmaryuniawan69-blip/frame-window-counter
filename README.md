# Frame Window Counter — Geode

Target: Geometry Dash **2.2091**, Geode **v6.0.0**, Android ARM64.

## v0.3.0 implementation

- Separate **Frame Windows** menu entry and compact analysis popup.
- Live press/release event capture through `PlayerObject` hooks.
- Live events are indexed against `PlayLayer::update` calls (game-update frames), not the phone's display refresh rate or elapsed wall-clock time.
- Capture on/off, reset, latest-event manual FW1–FW12 stamping, and event statistics.
- Macro event import from CSV or NaNDL-style JSON.
- **Boundary Trial Scanner:** analyzes explicitly labeled accepted/rejected trial offsets, finds the contiguous accepted range, checks whether both sides are bracketed by rejected trials, and reports the observed discrete window width.
- Player 1 and Player 2 trial sets can be analyzed separately.
- A standalone C++ test covers complete, partial, non-contiguous, and contradictory trial data.

## Boundary scanner input

Set **Boundary Trial CSV filename** in Geode mod settings. Put that file in this mod's Geode save folder. Example:

```csv
offset_frames,accepted,player2
-3,0,0
-2,1,0
-1,1,0
0,1,0
1,1,0
2,0,0
```

- `offset_frames`: signed integer offset from the reference input frame; negative values are earlier and positive values are later.
- `accepted`: whether that trial produced the intended accepted outcome. Accepted values: `1`, `true`, `yes`, `success`, `accepted`. Rejected values: `0`, `false`, `no`, `fail`, `rejected`.
- `player2`: optional `0` or `1`.

Press **Scan Boundaries** in the mod menu. The scanner reports:

- Minimum and maximum accepted offsets.
- Whether every offset in that range was observed as accepted.
- Nearest rejected trial below and above the accepted range.
- Whether both boundaries are bracketed, and whether the nearest rejected samples are directly adjacent to the accepted range.
- Suggested midpoint offsets for the next trial when a boundary is bracketed but still spans untested frames (a binary-search-style narrowing step).
- Contradictory outcomes for the same offset, which are flagged instead of silently averaged.

A boundary is only considered exact if accepted offsets are contiguous and the nearest rejected samples are directly adjacent on both sides. If there are untested frames between rejected and accepted samples, the scanner suggests the next midpoint trial to narrow that side. The scanner does not invent missing outcomes.

### Important limitation

This is a **trial-data boundary analyzer**, not an autonomous physics simulator. It does not yet drive Geometry Dash through frame-offset retries or independently decide whether a trial succeeded. The `accepted` column must be labeled from observed trials. Fully automatic scanning would require deterministic replay/input injection and a reliable, level-specific success/failure criterion; those are not implemented or claimed here. The live hook records input frame indices but cannot, by itself, reveal an input's acceptance window.

## Macro event import

Set **Macro CSV filename** to a file in the mod save folder. Supported event CSV formats:

```csv
frame,window,action,player2
0,1,press,0
4,2,release,0
12,0,press,0
```

- `frame`: logical game-frame coordinate for imported events.
- `window`: measured value `1`–`12`; `0` means unknown.
- `action`: `press` or `release`.
- `player2`: optional `0` or `1`.

Timing-only CSV is also accepted:

```csv
time_ms,button,action
0,1,press
83.333,1,release
```

Timing-only imports remain unknown until a measured window is assigned. Native `.gdr`, `.gdr2`, and `.slc` macro formats are not yet parsed.

NaNDL-style JSON import expects a `frameWindows` array. Each entry needs `timePosition` and `frameWindow`; optional `isPlayer2` is respected. Values without a supplied window are not guessed.

## Automatic Android build (SDK + NDK provisioned in the cloud)

The repository includes `.github/workflows/build-android.yml`. When that workflow
runs on GitHub Actions, `geode-sdk/build-geode-mod` automatically provisions:

- Geode CLI.
- The Geode SDK version declared in `mod.json` (`v6.0.0`).
- Android64 Geode SDK binaries.
- An Android NDK toolchain for the ARM64 build.

You do **not** need to put the SDK or NDK inside this source ZIP, and they are
not included inside the resulting `.geode` mod. They are build tools installed
temporarily on the GitHub-hosted runner. The workflow uploads only the finished
`.geode` package as an artifact.

To use it: upload/extract this project into a GitHub repository, open **Actions**,
select **Build Geode Android mod**, and choose **Run workflow**. Download the
`frame-window-counter-android64` artifact after the run succeeds. A failed build
will show its compiler log in the workflow run; it must not be treated as an
installable mod.

For a local Android build, install the Android NDK and set `ANDROID_NDK_ROOT`,
then run `geode sdk install`, `geode sdk install-binaries -p android64`, and
`geode build -p android64`. See the official
[Geode Android build instructions](https://docs.geode-sdk.org/getting-started/create-mod).

## Build and tests

Run the standalone scanner tests on a host machine:

```sh
g++ -std=c++17 -Wall -Wextra -Werror tests/boundary_scanner_test.cpp -o boundary-scanner-test
./boundary-scanner-test
```

Build the Geode mod using Geode SDK v6.0.0 and the Android64 target:

```sh
geode build -p android64
```

The included GitHub Actions workflow builds the Android64 artifact and runs the scanner unit tests. Upload this project to a GitHub repository, then run **Actions → Build Geode Android mod**.

## Device notes

The data model is small and avoids background worker threads. The mod has not yet been compiled or tested on a Redmi A5. Verify the Android build and hook behavior on-device before relying on measurements.
