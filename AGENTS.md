# How to Implement Sun Exposure Risk

HarmonyOS smart watch codelab that estimates a sun exposure risk in real time. It fuses the ambient light and ambient temperature sensors (5-second moving average), turns them into a 0 to 100 score with an exposure gain for long strong light, maps the score to LOW, MODERATE, HIGH or VERY HIGH with hysteresis, shows it on a color-coded ring, and vibrates for HIGH and VERY HIGH with per-level cooldowns. A simulation mode with light and temperature sliders replaces missing sensors. The watch has no UV sensor; the score is an estimate, not a UV index. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page; app forced to dark color mode in `EntryAbility` |
| SDK | Target HarmonyOS 6.1.1(24), compatible 6.0.1(21) (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor` `AMBIENT_LIGHT`, `AMBIENT_TEMPERATURE`; `vibrator`), Ability Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.VIBRATE` |
| Tests | Local unit tests in `entry/src/test/` (`RiskModel`, `ExposureTracker`, `HapticThrottler`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Ring, score, level, advice, partial-fusion banner, simulation switch and sliders, event log; 1 s UI tick |
| `entry/src/main/ets/service/SensorFusion.ets` | Sensor subscriptions (200 ms), per-channel moving average, `UNSUPPORTED` detection, simulated samples |
| `entry/src/main/ets/model/RiskModel.ets` | Pure score and level functions (weights 0.7 light, 0.3 temperature; hysteresis ±3) |
| `entry/src/main/ets/model/ExposureTracker.ets` | Continuous strong-light time; resets after 60 s below 20,000 lx |
| `entry/src/main/ets/model/HapticThrottler.ets` | Alert decision and cooldowns (HIGH 5 min, VERY HIGH 2 min) |
| `entry/src/main/ets/model/RiskLevel.ets` | Level enum, labels, colors, advice |
| `entry/src/main/ets/service/Haptics.ets` | `haptic.effect.hard` preset when supported, else 300 ms vibration |
| `entry/src/main/ets/common/Constants.ets` | Every threshold, weight and interval |

## How the model works

- All tunables are in `Constants.ets`; `RiskModel`, `ExposureTracker` and `HapticThrottler` have no sensor or UI code, so change them together with their tests.
- A channel value is `NaN` when its newest sample is older than 3 s; with one channel missing the other gets weight 1 and the page shows "Partial fusion".
- If neither sensor exists the page switches to simulated data by itself.
- `onPageHide` stops the sensors and the timer, and exposure time is not counted in the background. Keep `sensor.off` paired with every `sensor.on`.
- Some watches do not expose `AMBIENT_TEMPERATURE` to third-party apps.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch, or on the emulator with simulated data. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep the "not a medical or UV index value" note in the README and UI.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
