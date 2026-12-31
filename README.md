# WhalekShot

> 给设置了「禁止截屏」标志（`WDA_EXCLUDEFROMCAPTURE`）的 **Whalek** 窗口强制截图的小工具。

Whalek 给自家窗口启用了 Windows 的防截屏保护，普通截图、`PrintWindow`、DWM 缩略图全部截不到（只能得到空白或被遮挡的画面）。WhalekShot 在 Whalek 进程内把窗口的显示亲和性标志清零，再把窗口提到最前，用 `BitBlt` 抓屏保存为 PNG。

- 单文件可执行，无任何第三方依赖
- 既支持「一键截一张」，也支持「常驻守护」——让 Win+Shift+S、Snipaste、微信截图等任何截图工具都能正常截 Whalek
- 只改内存里的窗口标志，**不改动 Whalek 的任何文件**，重启 Whalek 后自动恢复原状

> ⚠️ 本项目涉及向其它进程写入代码并创建远程线程（详见 [工作原理](#工作原理)），可能被杀毒软件 / EDR 拦截或告警。请先阅读 [免责声明](#免责声明)，自行评估使用风险。

## 目录

- [功能特性](#功能特性)
- [系统要求](#系统要求)
- [快速开始](#快速开始)
- [命令行参数](#命令行参数)
- [输出位置](#输出位置)
- [工作原理](#工作原理)
- [从源码编译](#从源码编译)
- [常见问题](#常见问题)
- [赞助](#赞助)
- [免责声明](#免责声明)
- [许可证](#许可证)

## 功能特性

| 功能 | 说明 |
| --- | --- |
| 一键截图 | 双击运行，自动找到 Whalek 窗口 → 清标志 → 抓图 → 保存 PNG，全程约 0.3 秒 |
| 常驻守护 | `--keep` 模式每 0.2 秒轮询一次窗口标志，被重设就立刻清掉 |
| 自动保存回退 | 默认存到 `图片\Whalek截图`，不可写时依次回退到桌面、程序目录、`%TEMP%` |
| 运行日志 | 每次运行的关键步骤追加写入程序目录下的 `WhalekShot.log`，便于排障 |
| 脚本友好 | `--no-pause` 截完不等待按键，可直接用于批处理 / 计划任务 |
| 无依赖 | 仅依赖 .NET Framework 4（Windows 7 SP1 以上系统自带） |

## 系统要求

- **Windows 10 2004（19041）及以上**：`WDA_EXCLUDEFROMCAPTURE` 在该版本起才完整支持（Windows 11 同样适用）
- **Whalek 为 64 位进程**：注入的机器码按 x64 编写，32 位进程不适用
- **权限**：建议以管理员身份运行（需要以 `PROCESS_ALL_ACCESS` 打开 Whalek 进程，通常需要与 Whalek 同级或更高权限）
- **.NET Framework 4.x**：`WhalekShot.exe` 为 .NET 程序

## 快速开始

### 用法一：一键截一张（最简单）

1. 先打开 Whalek，并保持主窗口可见（不要最小化到托盘）。
2. 双击 `WhalekShot.exe`（建议右键 →「以管理员身份运行」）。
3. 黑色控制台窗口会一闪，显示 `已保存: <路径>`；按任意键关闭。
4. 图片默认保存在 `图片\Whalek截图\Whalek_YYYYMMDD_HHmmss.png`。

> 截图瞬间 Whalek 会被短暂提到最前，截完恢复非置顶状态。

### 用法二：常驻守护（让任意截图工具都能截）

```bat
WhalekShot.exe --keep
```

1. 打开命令行窗口运行上面的命令，保持窗口开着。
2. 此后 Whalek 无论何时重新设置防截屏标志，守护进程都会在 **0.2 秒内** 清掉。
3. 这时可以直接用 `Win + Shift + S`、Snipaste、微信截图等任意工具截 Whalek。
4. 关闭命令行窗口（或按 `Ctrl + C`）即停止守护，Whalek 立刻恢复防截屏。

### 示例命令

```bat
:: 截一张，存到指定目录
WhalekShot.exe --out=D:\Shots

:: 脚本调用：不等待按键
WhalekShot.exe --no-pause --out=D:\Shots

:: 常驻守护
WhalekShot.exe --keep
```

## 命令行参数

| 参数 | 说明 |
| --- | --- |
| （无参数） | 一次性截图。默认等待按键后退出 |
| `--keep` | 常驻守护模式：每 0.2 秒检查一次防截屏标志，发现被设置就立刻清掉；`Ctrl + C` 退出 |
| `--out=<目录>` | 指定截图保存目录（默认 `图片\Whalek截图`，不可写时自动回退） |
| `--no-pause` | 结束后不等待按键（脚本 / 计划任务调用时使用） |
| `--pause` | 结束后等待按键（覆盖 `--no-pause`） |

> 仅当控制台输入被重定向（例如由脚本启动）时，程序默认不等待按键。

## 输出位置

`WhalekShot.exe` 按以下顺序尝试保存，取第一个可写的目录：

1. `--out=` 指定的目录（若指定）
2. `图片\Whalek截图\`（即 `%USERPROFILE%\Pictures\Whalek截图`）
3. `桌面\Whalek截图\`
4. 程序所在目录 `\Whalek截图\`
5. `%TEMP%\Whalek截图\`

文件名固定为 `Whalek_YYYYMMDD_HHmmss.png`。实际保存路径会打印在控制台，并写入程序目录下的 `WhalekShot.log`。

日志文件 `WhalekShot.log` 与 `WhalekShot.exe` 同目录，内容形如：

```text
[2026-12-29 17:25:26.954] start args=[]
[2026-12-29 17:25:26.959] found hwnd=0x741CFE pid=51572
[2026-12-29 17:25:27.229] shot ok=True saved=...\Whalek截图\Whalek_20261229_172527.png error=
```

## 工作原理

### 为什么普通截图工具截不到 Whalek

Whalek 调用 `SetWindowDisplayAffinity(hwnd, WDA_EXCLUDEFROMCAPTURE)` 给窗口设置防截屏标志（值 `0x11`）。一旦设置，桌面窗口管理器（DWM）在合成画面时就会把该窗口内容排除，任何截图、`PrintWindow`、DWM 缩略图都只能得到空白。

问题在于：**按文档，`SetWindowDisplayAffinity` 只能由窗口所属的进程调用**，外部进程调用会返回 `ERROR_ACCESS_DENIED`。所以只能从「让 Whalek 自己执行清理」入手。

### 本工具的做法

1. **找窗口**：`EnumWindows` 枚举所有可见顶层窗口，取标题**精确等于** `Whalek` 的那个，得到窗口句柄 `hwnd` 与进程 `pid`。
2. **把窗口摆到最前**：`ShowWindow` + `SetWindowPos`（临时 `TOPMOST` 再取消）+ `SetForegroundWindow` + `BringWindowToTop`，等约 220 ms 让画面稳定。
3. **清标志**：`GetWindowDisplayAffinity` 读到非 0 时，向 Whalek 进程注入一小段 x64 机器码执行 `SetWindowDisplayAffinity(hwnd, 0)`，再复查一次；仍非 0 则报错。
4. **抓屏**：`GetWindowRect` 取窗口矩形，`GetDC(0)` 取屏幕 DC，`BitBlt` 复制整块区域到 `Bitmap`（抓之前再确认一次标志，被重设就立刻清掉）。
5. **保存 PNG**：按上一节的目录顺序写入；结束后取消置顶，恢复原状。

注入的机器码等价于：

```asm
mov rcx, <hwnd>                    ; 窗口句柄
mov edx, 0                         ; 新标志 = WDA_NONE
mov rax, <SetWindowDisplayAffinity>
call rax
ret
```

调用链：`OpenProcess(0x1F0FFF)` → `VirtualAllocEx` → `WriteProcessMemory` → `CreateRemoteThread` → `WaitForSingleObject(3000)` → 用 `GetExitCodeThread == 1` 判断成功，随后 `VirtualFreeEx` 释放内存。函数地址通过 `GetProcAddress(GetModuleHandle("user32.dll"), "SetWindowDisplayAffinity")` 取得（`user32.dll` 在各进程中基址相同，故地址在目标进程同样有效）。

### 设计取舍

- **只改内存标志，不改文件**：不改动 Whalek 的程序文件，也不需要重启 Whalek；效果随 Whalek 重启自动恢复。
- **常驻模式 (`--keep`) 的存在意义**：Whalek 可能在窗口重绘 / 定时器触发时重新设置标志，清一次不够；守护模式每 0.2 秒轮询并压制，代价是守护进程必须一直开着。
- **抓屏前复查**：清标志与真正抓屏之间存在竞态窗口，所以源码抓屏前会再查一次标志，必要时再次注入。
- **屏幕像素抓取而非离屏渲染**：`BitBlt` 抓的是屏幕合成后的像素，因此截图时窗口必须真正显示在屏幕上且未被其他置顶窗口大面积遮挡。

## 从源码编译

源码在 `WhalekShot.cs`（单文件，约 300 行）。使用 .NET Framework 自带的 C# 编译器即可，无需 Visual Studio：

```bat
"%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe" ^
  /nologo /optimize+ /target:exe /out:WhalekShot.exe ^
  /r:System.Drawing.dll WhalekShot.cs
```

> **必须使用 64 位编译器（`Framework64`）**：注入代码中的 `SetWindowDisplayAffinity` 地址取自当前进程的 `user32.dll` 基址，32 位进程中算出的地址与 64 位 Whalek 进程中的真实地址不同，直接使用会注入失败。同时目标 Whalek 也必须是 64 位进程。

## 常见问题

**Q：提示「没有找到 Whalek 窗口」？**
请先打开 Whalek，并确保主窗口处于可见状态（不是最小化到托盘）。窗口标题必须精确为 `Whalek`。

**Q：提示「清除防截屏标志失败 aff=0x...」？**
通常有三类原因：权限不足（请以管理员身份运行）；Whalek 并非 64 位进程；安全软件拦截了进程注入 / 远程线程。可在 `WhalekShot.log` 中查看详细记录。

**Q：截出来是空白？**
确认 Whalek 已登录且显示主界面，没有被最小化到托盘；另外部分 GPU 覆盖层（某些视频播放器）或其它置顶窗口可能遮挡画面。

**Q：杀毒软件 / Windows Defender 报毒？**
`OpenProcess` + `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread` 是典型的进程注入组合，被杀软行为检测命中属于正常现象。若信任本工具，可将程序目录加入排除项；否则请勿使用。

**Q：守护模式关掉后还能截吗？**
不能。关闭守护后 Whalek 会立刻恢复防截屏。需要时可再次运行 `--keep`。

**Q：支持多显示器 / 高 DPI 吗？**
程序启动时调用 `SetProcessDPIAware()`，按物理像素抓屏；窗口位于副屏同样可用。但窗口不能跨越屏幕边界，否则超出屏幕的部分无法抓到。

**Q：截到的图为什么不是“完美窗口内容”？**
`BitBlt` 抓的是屏幕当前像素，因此图里是窗口**当前显示的样子**（含滚动条位置、光标等屏幕内容）。它不会像 `PrintWindow` 那样离屏渲染完整窗口。

## 赞助

如果觉得这个工具帮到了你，可以扫码请作者喝杯咖啡，感谢支持！

![微信收款码](https://github.com/Luxs0916/Whalek-Screenshot-tool/blob/main/wechat-pay.jpg?raw=true)
## 免责声明

- 本项目仅供**个人学习与合法的本地使用**，使用者应自行确保其使用行为符合当地法律法规以及 Whalek 的服务条款。
- 请仅对本机上自己有权访问的 Whalek 窗口使用本工具，**不要**用于未经授权获取他人屏幕内容。
- 本工具会向 Whalek 进程写入并执行一小段代码，可能导致 Whalek 崩溃或被安全软件拦截；请在重要操作前自行备份，风险自负。
- 项目作者不对因使用本工具产生的任何直接或间接损失负责。

## 许可证

本项目采用 [MIT License](LICENSE) 开源，详见仓库根目录的 `LICENSE` 文件。

