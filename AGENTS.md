# Battery Monitor Wearable

HarmonyOS smart watch app that reads the battery level, either on demand or every 15 seconds in a continuous background task, sends a notification when the level moves between low, medium and OK, and lists saved measurements from a local database. A Lottie splash screen opens first. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 5.0.1(13) compatible, 5.1.1(19) target (`build-profile.json5`) |
| Kits | Basic Services Kit (`batteryInfo`), Background Tasks Kit, Notification Kit, ArkData (`relationalStore`), Ability Kit, Sensor Service Kit (only a leftover `sensor.off`), ArkUI, Performance Analysis Kit |
| OHPM packages | `@ohos/lottie` `^2.0.0` (root `oh-package.json5`) |
| Permissions | `ohos.permission.KEEP_BACKGROUND_RUNNING` |
| Background mode | `dataTransfer` on `EntryAbility` |
| Tests | Only the DevEco template tests exist (`src/test`, `src/ohosTest`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/SplashPage.ets` | Only registered page; `Navigation` host, opens `Index` after 2 s |
| `entry/src/main/ets/pages/Index.ets` | Background task, polling, notification and the main buttons |
| `entry/src/main/ets/pages/BatteryDetailPage.ets` | History list, newest first |
| `entry/src/main/ets/data/BatteryTable.ets`, `entry/src/main/ets/util/CommonConstantsDb.ets` | Table `battery_measure` in `bluetooth_conn_monitor.db` |
| `entry/src/main/ets/animation/LottieAnimation.ets` | Canvas wrapper around Lottie |
| `entry/src/main/resources/rawfile/charging_battery.json` | Splash animation |

## Before it runs

- Accept the notification prompt; without it the level changes are silent.

## How monitoring works

- Levels: up to 15% is `LOW`, up to 40% is `MID`, above is `OK`. A notification is sent only when the level changes and the background task runs.
- Only "Measure Now" writes to the database; the 15 s polling does not.
- `aboutToDisappear` of `Index` stops the task and the timer.
- `SplashPage` and `Index` both declare `@Provide('NavPathStack')` with their own stack. Only the one in `SplashPage` is bound to `Navigation`; if history does not open, change `Index` to `@Consume`.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator; real level changes need a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- The repo is named `smart-reminder` and the app label is SmartReminder, while the README title is Battery Monitor Wearable; keep the repo name.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
