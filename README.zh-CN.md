# QcomPower

[English](README.md) | 中文

> [!CAUTION]
> **分发声明：请勿将本项目及其发布文件发布或转载至酷安，严禁使用任何中国的网盘进行分发。**

小米平板 6S Pro（`sheng`）高通 PM8550 / PM8550B 电池类微型端口驱动（`QcomPower.sys`）与 GPIO 实体按键驱动（`ShengKeys.sys`）。

## 主要功能

- 经 ADSP `battmgr` 上报电量、双电芯 mWh 容量、健康度与充放电状态
- 音量加/减与电源 GPIO 按键上报
- HyperOS 风格的霍尔盖合/平板模式仲裁，盖合带 400 ms 去抖
- 指纹触摸唤醒桥接：监听 [`FpcFingerprint`](https://github.com/SharkyWoA/FpcFingerprint)（`WinShengFpc` v1.0.50.0+）经 `\Callback\ShengFpcWake` 发来的通知，发出与霍尔开盖相同的 HID System Wake Up 脉冲，使息屏（Modern Standby）时触摸指纹即可点亮屏幕。盖合待定或已生效时不唤醒，手指持续按压有 2 秒节流。契约见 `src/WinShengFpcWakeIpc.h`（两仓字节一致）。

作为子模块集成于 [SharkyWoA-sheng](https://github.com/SharkyWoA/SharkyWoA-sheng)。

## 许可证

本项目采用 **GNU Affero General Public License v3.0 或更高版本（`AGPL-3.0-or-later`）** 开源，详见 [LICENSE](LICENSE)。
