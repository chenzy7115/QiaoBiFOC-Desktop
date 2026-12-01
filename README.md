# QiaoBi FOC Desktop

QiaoBi FOC 双电机驱动器（ESP32 FOC）的 Windows 调试上位机：安全握手、双路实时曲线、
TORQUE/VEL/POS/VELPOS 目标、PID 与保护参数、CSV 记录、故障诊断。

**本仓库只发布可运行的二进制版本，不发布源代码。**

## 下载

最新版本见 [Releases](https://github.com/chenzy7115/QiaoBiFOC-Desktop/releases)。

| 版本 | 文件 | 说明 |
| --- | --- | --- |
| v0.1.0（公开测试版） | `QiaoBiFOC_v0.1.0_win64_portable.zip` | Windows 10/11 x64 便携包，解压即用 |

每个版本附带 `SHA256SUMS.txt` 与发布说明。下载后请先校验 SHA256：

```powershell
Get-FileHash .\QiaoBiFOC_v0.1.0_win64_portable.zip -Algorithm SHA256
Get-FileHash .\QiaoBiFOC\QiaoBiFOC.exe -Algorithm SHA256
```

## 快速开始

1. 解压 ZIP，保持 `QiaoBiFOC.exe` 与 `_internal` 的相对位置不变。
2. 运行 `QiaoBiFOC\QiaoBiFOC.exe`；SmartScreen 提示时选择“更多信息 -> 仍要运行”。
3. 选择串口（115200）连接，等待“系统就绪”为“是”。
4. 选择模式 -> 应用模式 -> 设置目标；紧急情况按“STOP 停止全部”或拍硬件急停。

详细说明见包内 `README.txt`。

## 安全须知

- 首次测试必须移除螺旋桨/负载、固定电机与机构、使用限流电源、确认硬件急停可用，并由有经验人员在场。
- 首次目标从 0.05 A～0.1 A 开始，正常调试以不超过 0.4 A 为指导；测试中超过 0.5 A 应立即硬件中止。
- 软件 STOP、LIMIT、过流锁存与失联停止不能替代硬件急停、限流电源和驱动器保护。
- ALIGN ALL、CLEAR、FACTORY 等操作会让电机转动，执行前必须确认现场安全。
- 位置模式“停止本路”是撤销闭环输出，不是回到 0 rad；电机无保持力矩。

完整安全要求见包内 `SAFETY.txt`。

## 系统要求

- Windows 10 / 11 64 位。
- ESP32 FOC 板与 USB 串口（CH340/CP210x/FT232 等）。
- 不需要安装 Python；解压后约 190 MB。

## 已知限制

- 未做代码签名，SmartScreen 或部分杀毒软件可能提示；请以 SHA256 与本页发布信息为准。
- 仅在 COM7、M1 运动 + 轻载、M0 零目标保护的实机条件下完成最终专项；其他硬件组合需自行验证。
- 不含自动更新，新版本需手动下载。

## 反馈

- [Issues](https://github.com/chenzy7115/QiaoBiFOC-Desktop/issues)
- 邮箱：chenzy7115@gmail.com

反馈请附版本号、Windows 版本、串口芯片、固件版本、复现步骤和相关串口日志片段。

## 许可

专有许可，详见包内 `LICENSE.txt`；第三方组件遵循各自许可证（含 LGPLv3 的 Qt/PySide6），
详见 `THIRD_PARTY_NOTICES.txt` 与 `licenses\`。本软件不提供任何担保。
