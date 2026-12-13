# MT7922Bluetooth

A pioneering, first-of-its-kind native Bluetooth driver for macOS. Standalone, zero dependencies.

**Bluetooth Driver Index:** [Bluetooth-guide](https://github.com/angus666888/Bluetooth-guide)

---

> [!WARNING]
> **2.4 GHz 射频共用说明**：MT7922 / MT7902 等系列网卡的蓝牙与 Wi-Fi 共用 2.4 GHz 射频模块。若当前 Wi-Fi 尚未完成适配，热重启安装本驱动后首次开机可能出现 Kernel Panic 等异常，再次重启即可恢复正常。

> [!TIP]
> **日常使用建议**：日常使用时，建议将 `Info.plist` 中的 `MT7922BluetoothBcmTraceAllVsc` 设为 `false`，以减少内核日志输出。

---

## 核心特性

本驱动通过将硬件原生仿冒为苹果 `BCM_20703A1` 蓝牙芯片，实现开箱即用的完整系统体验：

* **纯独立驱动**：不依赖 `Lilu`、`BlueToolFixup` 等任何第三方注入框架或附加驱动。
* **零系统补丁**：无需对 `bluetoothd`、`airportd` 等系统守护进程打补丁，完整保留原生 Apple 蓝牙协议栈功能。
* **生态支持**：支持 **隔空投送（AirDrop）** 至该 Mac。

> [!IMPORTANT]
> **唯一前提**：加载本驱动前，请确保已正确完成本机的 **USB 定制**。除此之外无需任何额外配置。

---

## 支持的硬件列表

| 厂商 (Vendor) | 支持的设备 ID (`VID:PID`) |
| :--- | :--- |
| **MediaTek** | `0e8d:7922` `0e8d:c616` `0e8d:d616` `0e8d:e616` `0e8d:0616` |
| **MediaTek OEM** | `35f5:7922` |
| **Foxconn** | `0489:e0d8` `0489:e0d9` `0489:e0e2` `0489:e0e4` `0489:e0f1`<br>`0489:e0f5` `0489:e0f6` `0489:e102` `0489:e152` `0489:e153` |
| **IMC Networks / AzureWave** | `13d3:3568` `13d3:3585` `13d3:3605` `13d3:3607`<br>`13d3:3610` `13d3:3614` `13d3:3615` |
| **Lite-On** | `04ca:3804` `04ca:38e4` |

---

## Community

* **QQ 讨论交流群：** `708393964`

---

## Acknowledgements

* 本项目仅参考了 Linux MediaTek 蓝牙驱动实现，在此致谢。

---

## Legal

> [!CAUTION]
> **作者保有本项目全部权利。** 未经授权禁止反编译或二次修改；如需反编译或修改，请务必提前向作者申请。
