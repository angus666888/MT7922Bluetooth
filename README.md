# MT7922Bluetooth

> **A disruptive Bluetooth driver for macOS.**

> [!WARNING]
 **注意**：MT7922/7902等等等系列蓝牙公用2.4G射频，如果wifi没做好适配热重启安装本驱动可能导致第一次开机panic之类的，**重启**后解决。

[![Platform](https://img.shields.io/badge/Platform-macOS-black?logo=apple)](https://github.com/angus666888/Bluetooth-guide)
[![Standalone](https://img.shields.io/badge/Dependency-Standalone%20(No%20Lilu)-brightgreen)](#核心特性)
[![Emulation](https://img.shields.io/badge/Emulation-BCM__20703A1-blue)](#核心特性)
[![QQ Group](https://img.shields.io/badge/QQ%E4%BA%A4%E6%B5%81%E7%BE%A4-708393964-12B7F5?logo=tencentqq)](#讨论与交流)

**蓝牙总览与指南**：[Bluetooth-guide](https://github.com/angus666888/Bluetooth-guide.git)

日用顺手把 Info.plist 里的 MT7922BluetoothBcmTraceAllVsc 关成 false 省点日志

---

## 核心特性

本驱动通过将硬件仿冒为苹果原生 **`BCM_20703A1`** 蓝牙芯片，实现开箱即用的原生体验：

- **纯独立驱动**：不依赖 `Lilu`、`BlueToolFixup` 等任何第三方附加驱动。
- **零系统补丁**：无需对 `bluetoothd`、`airportd` 等系统进程打补丁，完整实现纯原生 Apple 蓝牙功能。
- **生态支持**：支持 **隔空投送（AirDrop）** 至该 Mac。

> [!IMPORTANT]
> **唯一前提**：加载本驱动前，请确保已正确完成本机的 **USB 定制**。除此以外无需任何额外配置。



---

## 支持的硬件列表

| 厂商 (Vendor) | 支持的设备 ID (`VID:PID`) |
| :--- | :--- |
| **MediaTek** | `0e8d:7922` `0e8d:c616` `0e8d:d616` `0e8d:e616` `0e8d:0616`|
| **MediaTek OEM** | `35f5:7922` |
| **Foxconn** | `0489:e0d8` `0489:e0d9` `0489:e0e2` `0489:e0e4` `0489:e0f1`<br>`0489:e0f5` `0489:e0f6` `0489:e102` `0489:e152` `0489:e153` |
| **IMC Networks / AzureWave** | `13d3:3568` `13d3:3585` `13d3:3605` `13d3:3607`<br>`13d3:3610` `13d3:3614` `13d3:3615` |
| **Lite-On** | `04ca:3804` `04ca:38e4` |

---

## 讨论与交流

- **QQ 讨论交流群**：`708393964`

---

## 致谢

- 本项目仅参考了 Linux MediaTek 蓝牙驱动实现，在此致谢。

---

## 版权声明

> [!CAUTION]
> **作者保有本项目全部权利。** 未经授权禁止反编译或二次修改；如需反编译或修改，请务必提前向作者申请。
