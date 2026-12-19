# How to Build Animation Toolkit

Smart wearable (HarmonyOS watch) codelab: a reference library of seven ArkUI animation patterns, picked from a chip row on one page. Keyframes runs `keyframeAnimateTo` through three states with their own curves; Orbit moves a marker along a circular SVG `motionPath`; Geometry morphs a recovery card with `geometryTransition`; Hero pushes a detail destination with `sharedTransition`; Control starts, pauses and stops an `AnimatedDrawableDescriptor` through its `AnimationController`; Options shows the `AnimationOptions` (duration, iterations, frame durations, auto play); Value drives a breathing indicator with a 0-to-1 `SimpleAnimatorOptions` animator. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a hero destination |
| SDK | Target HarmonyOS 6.0.0(20), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | ArkUI (`keyframeAnimateTo`, `motionPath`, `geometryTransition`, `sharedTransition`, `AnimatedDrawableDescriptor`, `Animator`, `SimpleAnimatorOptions`), `@ohos.arkui.drawableDescriptor`, `@ohos.multimedia.image`, Ability Kit |
| Permissions | `ohos.permission.INTERNET` (declared; the app makes no network calls) |
| Tested on | Huawei Watch 5, wearable simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Pattern chips (`patternNames`), one `@Builder` per pattern, `HeroDetailPage` destination, `Navigation` host |
| `entry/src/main/ets/model/AnimationDescriptorFactory.ets` | `createClockFrames()`: media resources to `PixelMap` frames to `AnimatedDrawableDescriptor` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |

## Animation gotchas

- `motionPath` only moves the component when a `translate` state change runs inside the same `animateTo`.
- The `AnimationController` is fetched only after the `Image` with id `clock-frame-preview` is mounted; leaving the Control pattern stops it, and `aboutToDisappear` stops it and cancels the value animator.
- Both hero elements share the id `workout-hero`; change them together.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
