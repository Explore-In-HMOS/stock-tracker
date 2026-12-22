# Stock Tracker

Smart wearable (HarmonyOS watch) demo with a two-icon menu. "Charts" opens a vertical `ArcSwiper` of ten assets (names, values and daily change hard-coded, 30 days of random history) with a VChart line chart each, plus an alarm button that publishes a daily "check your portfolio" reminder at a time picked with `TimePicker`. "News" opens an `ArcSwiper` of five hard-coded headlines, each with the same bundled video. Every swipe and tap triggers a haptic preset. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a builder route map |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`ArcSwiper`, `ArcDotIndicator`, `ArcButton`, `Video`, `TimePicker`), Background Tasks Kit (`reminderAgentManager`), Notification Kit, Sensor Service Kit (`vibrator`), Basic Services Kit |
| Third-party | `@visactor/harmony-vchart` ^1.13.5 (declared in the root `oh-package.json5`) |
| Permissions | `ohos.permission.PUBLISH_AGENT_REMINDER`, `ohos.permission.VIBRATE` |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/MenuPage`, requests notification permission |
| `entry/src/main/ets/pages/MenuPage.ets` | Menu and `Navigation` route map (`ChartsPage`, `NewsPage`) |
| `entry/src/main/ets/pages/ChartsPage.ets` | Asset swiper, crown-driven, with the alarm button |
| `entry/src/main/ets/pages/NewsPage.ets` | News swiper |
| `entry/src/main/ets/components/FinancialListTile.ets` | Asset card and VChart spec |
| `entry/src/main/ets/components/SetAnAlarm.ets` | Time picker, `publishReminder` / `cancelReminder` (alarm type, snooze 5 min) |
| `entry/src/main/ets/components/NewsListTile.ets` | Headline with `Video` from `media/sample.mp4` |
| `entry/src/main/ets/viewmodel/ListViewModel.ets` | Hard-coded assets and the random history generator |
| `entry/src/main/ets/model/` | Asset, news and VChart spec types |
| `entry/src/test/`, `entry/src/ohosTest/` | Template unit and instrument tests (hypium) |

## Before it runs

- All market data and news are mock values; there is no network call or API key.
- Notifications must be allowed on the watch for the reminder to show.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` and fetches VChart.
2. Signing: `signingConfigs` is empty; use automatic signing or a profile with the watch UDID.
3. Build: `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- Keep visible text in `resources/base/element/string.json`.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
