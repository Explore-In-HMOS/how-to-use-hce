# HcePayment

HarmonyOS smart watch skeleton for NFC host card emulation (HCE) payments. The main page shows a "Contactless Payment" card with **Add Card** (stores one card named "My Lucky Card" and five empty single-use keys, SUKs) and **Remove**. `HceHandler` starts a `cardEmulation.HceService` for three payment AIDs; on each `hceCmd` from a POS terminal it sends a dummy APDU response, consumes one SUK and, when the app is in the foreground, routes to a success page or a "No suk left" page. The real payment protocol is left as a TODO. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | Target HarmonyOS 5.1.1(19), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | Connectivity Kit (`cardEmulation`), ArkData (`relationalStore`), Ability Kit (`bundleManager`) |
| Permissions | `ohos.permission.NFC_CARD_EMULATION` |
| Bundle name | `com.hmosdemos.wearable.how_to_use_hce` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Card view, Add Card / Remove buttons, enables HCE in `onPageShow` (foreground mode) |
| `entry/src/main/ets/util/HceHandler.ets` | Starts `HceService` with the AID list, handles `hceCmd`, transmits the dummy response, routes pages |
| `entry/src/main/ets/rdb/Rdb.ets` | Singleton encrypted RDB store `main.db` (S4), creates tables `cards` and `suks` at version 0 |
| `entry/src/main/ets/rdb/tables/CardTable.ets`, `SukTable.ets` | Single card row (`id = 1`) and SUK rows, stored as JSON |
| `entry/src/main/ets/model/Card.ets`, `SUK.ets` | Data shapes; fields are TODO stubs |
| `entry/src/main/ets/viewmodel/CardVM.ets` | `@Observed` singleton holding the current card |
| `entry/src/main/ets/components/CardTransferSuccess.ets`, `NoSuk.ets` | Result pages (`NavDestination`) |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Enables HCE in background mode in `onCreate`, inits the RDB before loading the page |
| `entry/src/main/module.json5` | `HOST_APDU_SERVICE` action and the `payment-aid` metadata entries |

## Before it runs

- The AID list exists twice: `payment-aid` metadata in `module.json5` and `paymentAid` in `HceHandler.ets`. Keep them identical.
- `hceElementName.bundleName` in `HceHandler.ets` must equal the app's bundle name in `AppScope/app.json5`.
- The watch needs NFC with HCE support; the handler checks `canIUse('SystemCapability.Communication.NFC.Core')` and `cardEmulation.hasHceCapability()` and silently does nothing otherwise.
- The response in `HceHandler.ets` is a placeholder ("GOOD LUCK :)" plus `90 00`), not a payment protocol. A real terminal will not accept it.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch with NFC; the emulator has no card emulation. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or real card data or keys.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
