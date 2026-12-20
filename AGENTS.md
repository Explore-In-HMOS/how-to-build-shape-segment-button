# How to Build Shape Segment Button

HarmonyOS smart watch codelab: a workout mode selector card for the round screen. The visible page (`Index`) shows an oval glow clipped with `EllipseShape`, a bezier silhouette clipped with `PathShape`, Run/Walk/Cycle and Easy/Base/Hard pills, metric tiles clipped with `RectShape`, and a settings panel whose Refresh and Open/Fold buttons run `ExpandedMenuOptions` actions and inspect `FrameNode.getChild(0, ExpandMode)`. A second component, `AdvancedModuleShowcase`, has the real `MultiCapsuleSegmentButtonV2`, `SegmentButton` and an `AddFormMenuItem` menu, but no page mounts it. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) |
| SDK | Target HarmonyOS 6.0.0(20), compatible 5.1.0(18) (`build-profile.json5`); hvigor model 6.0.0 |
| Kits | ArkUI (`EllipseShape`, `PathShape`, `RectShape`, `ExpandedMenuOptions`, `ExpandMode`; in the unused component `MultiCapsuleSegmentButtonV2`, `SegmentButton`, `SegmentButtonItemOptionsArray`, `AddFormMenuItem`), Ability Kit (`Want`) |
| Permissions | `ohos.permission.INTERNET` (no network code uses it) |
| Bundle | `com.hmosdemos.wearable.how_to_build_shape_segment_button` |
| Tested on | Huawei Watch 5, HarmonyOS wearable emulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Entry page: `ShapePreview`, `ModePill`, `IntensityPill`, `MetricTile`, `SettingsPanel` (id `settingsPanel`), card with id `workoutWidgetCard`, status text |
| `entry/src/main/ets/pages/AdvancedModuleShowcase.ets` | Not mounted anywhere: V2 multi-capsule segment button (Run/Walk/Cycle, kept single-select in `$selectedIndexes`), legacy capsule `SegmentButton` (Easy/Base/Hard), `WidgetFormMenu` builder with `AddFormMenuItem` |
| `entry/src/main/resources/base/media/icon_*.svg` | Icon layers; not referenced from code |

## Gotchas

- To show the segment buttons, mount `AdvancedModuleShowcase()` in `Index` and bind `WidgetFormMenu` with `bindContextMenu`; it is not in `main_pages.json` because it is not an `@Entry`.
- `formWant` in `AdvancedModuleShowcase.ets` uses bundle `com.example.howtobuildshapesegmentbutton` and form `WorkoutModeSelector`; the app bundle differs and the module declares no form extension, so "Add widget" has nothing to add.
- Mode values (pace, distance, accent color) are hard-coded switch tables in `Index.ets`; no sensor or workout data is read.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
