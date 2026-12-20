# How to Implement Weather Features for HarmonyOS Wearables

HarmonyOS smart watch sample of reusable weather UI cards for round screens, shown on one `ArcList` showcase page with mock data: a header card, a weather announcement card that highlights words one by one on a timer (visual only, no speech), a current weather card (temperature, condition, feels like, humidity, wind, UV), a 5-day forecast card, a details row, mini cards for four conditions (sunny, rainy, snowy, stormy) and a Celsius/Fahrenheit comparison. Despite the repo name it does not call Weather Service Kit or any weather API. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page (`pages/WeatherCardsShowcase`) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `ArcListItem`), Ability Kit, Performance Analysis Kit, Core File Kit (template backup ability). No Weather Service Kit, no network |
| Permissions | None |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/WeatherCardsShowcase.ets` | Showcase page, mock data, word highlight timer (`startWordAnimation`, stops after 30 s) |
| `entry/src/main/ets/components/CurrentWeatherCard.ets` | Current conditions card, computes its own height |
| `entry/src/main/ets/components/ForecastCard.ets` | Multi-day forecast, `maxDays`, optional precipitation; `createForecastCardProps`, `ForecastValidator` |
| `entry/src/main/ets/components/TTSAnnouncementCard.ets` | Word-by-word highlight driven by `currentWordIndex`; `TTSTextProcessor` helpers |
| `entry/src/main/ets/components/WeatherDetailsRow.ets` | Humidity, wind (km/h), UV columns |
| `entry/src/main/ets/types/WeatherTypes.ets` | `WeatherCondition`, data and prop interfaces, `TemperatureConverter`, `WeatherDataValidator` |
| `entry/src/main/ets/utils/WeatherIconHelper.ets` | Condition to `$r('app.media.*')` icon and color mapping |
| `entry/src/main/ets/constants/WearableLayout.ets`, `WeatherTheme.ets` | Sizes, spacing, colors, font sizes |
| `entry/src/main/resources/base/media/` | SVG icons per condition plus `humidity`, `wind`, `uv_index`, `speak`, `info` |

## Component conventions

- ArkTS `@Prop` cannot be optional, so "not provided" is a sentinel: `-999` for `feelsLike`, `-1` for humidity, wind and UV, `''` for location.
- Temperatures are stored in Celsius; `temperatureUnit: 'F'` converts at display time.
- Icon lookup uses `switch` statements instead of indexed access for ArkTS compliance; keep that pattern when adding a condition (enum value, icon SVG, both switch blocks, display name).

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
