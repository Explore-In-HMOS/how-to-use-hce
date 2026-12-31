> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/how-to-use-hce/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# HcePayment

This app shows how to implement hce payment feature.

# Preview

<div>
  <img src="screenshots/1.png" width="24%">
  <img src="screenshots/2.png" width="24%">
  <img src="screenshots/3.png" width="24%">
  <img src="screenshots/4.png" width="24%">
</div>

# Use Cases

- Use NFC to make payments, both when the app is open and when it's closed.

# Technology

## Stack

- **Languages**: ArkTS, ArkUI
- **Frameworks**: HarmonyOS SDK 5.1.0(18)
- **Tools**: DevEco Studio Version 5.1.1.830
- **Libraries**:
    - @kit.ArkData
    - @kit.ConnectivityKit

## Required Permissions

- `ohos.permission.NFC_CARD_EMULATION`
  > To make payment

# Directory Structure

```
entry/src/main/ets/
├───components
│       CardTransferSuccess.ets
│       NoSuk.ets
├───entryability
│       EntryAbility.ets
├───entrybackupability
│       EntryBackupAbility.ets
├───model
│       Card.ets
│       SUK.ets
├───pages
│       Index.ets
├───rdb
│   │   Rdb.ets
│   └───tables
│           CardTable.ets
│           SukTable.ets
├───util
│       HceHandler.ets
└───viewmodel
        CardVM.ets
```

# Constraints and Restrictions

## Supported Device

* Huawei Watch 5

# License

**HcePayment** is distributed under the terms of the MIT License
See the [LICENSE](./LICENSE) for more information.