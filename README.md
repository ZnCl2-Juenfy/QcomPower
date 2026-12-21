# QcomPower

English | [中文](README.zh-CN.md)

> [!CAUTION]
> **分发声明：请勿将本项目及其发布文件发布或转载至酷安，严禁使用任何中国的网盘进行分发。**

Qualcomm PM8550 / PM8550B battery class miniport (`QcomPower.sys`) and GPIO hardware keys driver (`ShengKeys.sys`) for Xiaomi Pad 6S Pro (`sheng`).

## Features

- Battery percentage, dual-cell mWh capacity, SOH, and charging telemetry via ADSP `battmgr`
- Volume Up / Down and Power GPIO key reporting
- The rear flashlight uses a dedicated ShengKeys HID collection (FF58, usage 4). Report 4 controls power and lease renewal and returns status. Report 5 selects one of 16 brightness levels. Only an explicit start can enable PM8550 channel 0.
- The [sheng torch profile](https://github.com/MiCode/vendor_qcom_proprietary_camera-devicetree/blob/97759c8131e18ed2d56bca3d15cca5ef011c8abe/sheng-sm8550-camera-sensor.dtsi#L171-L187) allows up to 400 mA for 5 seconds, then 250 mA. Hardware protection stays in place. The driver requests off at screen-off, sleep, a missed 6-second lease, or 5 minutes. Software timeouts depend on a running OS.
- HyperOS-style Hall lid/tablet arbitration with a 400 ms close debounce
- Fingerprint wake-on-touch bridge: listens on `\Callback\ShengFpcWake` from [`FpcFingerprint`](https://github.com/SharkyWoA/FpcFingerprint) (`WinShengFpc` v1.0.50.0+) and emits the same HID System Wake Up pulse as Hall lid-open, so a finger touch turns the display on during Modern Standby. A pending or committed lid-close vetoes the wake, and a resting finger is throttled for 2 s. Contract: `src/WinShengFpcWakeIpc.h` (byte-identical in both repos).

Built as part of [SharkyWoA-sheng](https://github.com/SharkyWoA/SharkyWoA-sheng).

## License

Licensed under the **GNU Affero General Public License v3.0 or later (`AGPL-3.0-or-later`)**. See [LICENSE](LICENSE).
