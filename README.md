# ROD-W09 KernelSU One-Click（MagicOS 8.1.0.188）

免解锁 BootLoader 的**临时 Root + KernelSU + ZygiskNext + LSPosed** 一键激活脚本。
适用于 **荣耀平板 V8 Pro 12.1（ROD-W09 / HNROD-M）**，系统 **ROD-W09 8.1.0.188(C00E185R5P7)**。

理论上可能适配 **荣耀平板9 Pro（换皮设备） / 荣耀70 Pro（共用内核）**，只要内核完全一致即可。可修改系统版本号验证，不可修改内核版本验证。

> ⚠️ 本脚本只做“激活”，**不精简任何系统应用**。旧版中的 `rod_w09_rootguard`（批量卸载 88 个系统包）已在本版中彻底移除。
> Root 为**临时 Root**：冷重启后失效，每次开机后需要重新运行一次脚本。解锁 BL 的永久 Root 方案不在本包范围内。

## 致谢

本项目基于酷安 **@缘起无名（23920409）** 成果修改而来。修改过程中使用酷安 **@李天缘（42623405）** 成果进行初步提权操作。
---

## 1. 包内容

```
Rod-W09-KSU-OneClick-8.1.0.188/
├─ Rod-W09-KSU-OneClick.cmd          双击启动（优先 pwsh，回退 Windows PowerShell）
├─ rod_w09_ksu_oneclick.ps1          主脚本（PowerShell 5.1+）
├─ SHA256SUMS.txt                    全部资产 SHA-256 校验值
├─ README.md                         本文件
├─ assets/
│  ├─ gl_sdy                               GhostLock 临时 root 载荷（来自 APK assets/exploit_static）
│  ├─ ksud                                 KernelSU 用户态工具
│  ├─ kernelsu_activate.ko                 KernelSU LKM 内核模块（v3.3.2）
│  ├─ ksu_rod_fix-v1.4.zip                 ashmem/网络策略修复 + late-load 标记模块
│  ├─ meta-overlayfs-13100-1.3.1.zip       元模块（overlayfs 挂载支持）
│  ├─ rod_w09_bootfix-v1.1.zip             soft-reboot 后恢复 SELinux Enforcing
│  ├─ rod_w09_zygisk_assistant-2.1.4-...    Zygisk Assistant
│  ├─ Zygisk-Next-1.5.3-880-22a1bf5-release.zip
│  └─ LSPosed-v2.2.3-7982-release.zip
├─ extras/
│  └─ KernelSU_v3.3.2_32767-release.apk    KernelSU 管理器（设备未安装时自动装）
├─ docs/
│  └─ 系统应用恢复清单.html                 旧版 rootguard 卸载的 88 个系统包勾选清单
└─ tools/
   ├─ adb.exe / AdbWinApi.dll / AdbWinUsbApi.dll   adb 1.0.41
```

### 安装到设备的 6 个模块

| 模块 ID | 版本 | 作用 |
|---|---|---|
| `zygisksu` | Zygisk Next 1.5.3 (880) | Zygisk 实现，为 LSPosed 提供注入环境 |
| `zygisk_lsposed` | LSPosed v2.2.3 (7982) | Xposed 框架（`System server: connected` 为正常） |
| `ksu_rod_fix` | 1.4 | 放行 ashmem 回退与 unlabeled 网络流量，修复 late-load 后音频/MediaProvider 共享内存；写入 `late-load-ran.txt` 标记 |
| `rod_w09_bootfix` | 1.1 | soft-reboot 后等待系统/框架稳定，自动把 SELinux 从 Permissive 恢复为 Enforcing |
| `zygisk-assistant` | v2.1.4-main-4c1842f | Zygisk 辅助（痕迹隐藏/DenyList 增强） |
| `meta-overlayfs` | 1.3.1 | 元模块，提供模块挂载 overlay（必须先于普通模块生效） |

> 本版**不再安装** `rod_w09_rootguard`。

---

## 2. 前提条件

- 设备：荣耀平板 V8 Pro（`ro.product.model=ROD-W09`，`ro.product.device=HNROD-M`）
- 系统：`ROD-W09 8.1.0.188(C00E185R5P7)`，Android 14（SDK 34），内核 `5.10.66-android12-9-ge639f4185278`
- 电脑：Windows 10/11，PowerShell 5.1 或 PowerShell 7（`pwsh`）
- 连接：USB adb 或无线调试 adb，电脑 `adb devices` 能看到设备为 `device` 状态
- **首次运行必须是一次干净冷启动后**：
  - `getenforce` 为 `Enforcing`
  - 没有已加载的 kernelsu 模块（`/sys/module/kernelsu` 不存在）
  - 没有可用的 `su`
- 设备上的 `me.weishu.kernelsu`（KernelSU 管理器）可以有，也可以没有；缺失时脚本会自动安装 `extras/` 里的 APK

> 已验证设备上不存在永久 root / 已解锁 BL 的需求，脚本全程基于 GhostLock 临时提权 + KernelSU LKM 模式。

---

## 3. 使用方法

### 3.1 标准流程（每次冷启动后）

1. **重启平板**并等待完全开机（解锁进入桌面，`sys.boot_completed=1`）。
2. 打开开发者选项中的 **USB 调试** 或 **无线调试**，确保电脑能连上。
   - 无线调试：手机端“使用配对码配对设备”，电脑执行
     `tools\adb.exe pair <IP>:<配对端口> <配对码>`，
     再用“无线调试”主页面显示的 `<IP>:<连接端口>` 执行 `tools\adb.exe connect <IP>:<端口>`。
3. 双击 **`Rod-W09-KSU-OneClick.cmd`**（或命令行带参数运行，见 3.2）。
4. 脚本依次自动执行并打印日志，直到出现：
   ```
   ONE-CLICK ACTIVATION COMPLETE
   ```
5. 打开 KernelSU 管理器可见“工作中/越狱模式”，LSPosed 管理器可见模块已激活。

### 3.2 命令行与参数

```powershell
# 推荐：指定设备序列号（多设备或无线 adb 时必须）
.\rod_w09_ksu_oneclick.ps1 -Serial 192.168.2.155:43551

# 保存日志证据到指定目录
.\rod_w09_ksu_oneclick.ps1 -Serial <serial> -EvidenceDir D:\rod-evidence

# 复用已存在的 GhostLock root（已处于 Permissive 且 34567 有监听）
.\rod_w09_ksu_oneclick.ps1 -Serial <serial> -ResumeGhostRoot

# 保留设备上的临时目录 /data/local/tmp/rod-gl/oneclick-<时间> 便于排查
.\rod_w09_ksu_oneclick.ps1 -Serial <serial> -KeepDeviceStage

# 通过 cmd 启动器传参
Rod-W09-KSU-OneClick.cmd -Serial <serial> -EvidenceDir D:\rod-evidence
```

| 参数 | 默认 | 说明 |
|---|---|---|
| `-Serial` | 自动（仅一台设备时） | adb 序列号；无线 adb 时为 `IP:端口`，若未连接脚本会尝试 `adb connect` |
| `-AssetsDir` | `.\assets` | 资产目录（需通过内置 SHA-256 校验） |
| `-Adb` | 包内 `tools\adb.exe` | 自定义 adb 路径 |
| `-EvidenceDir` | `%TEMP%\rod-w09-oneclick-<时间>` | 运行日志 `oneclick.log` 与失败现场转储目录 |
| `-GhostTimeoutSec` | 150 | 等待 GhostLock root shell 监听的秒数 |
| `-ReadyTimeoutSec` | 240 | soft-reboot 后等待系统就绪的秒数 |
| `-StableBeforeEnforceSec` | 15 | 切回 Enforcing 前要求 zygote/system_server PID 稳定的秒数 |
| `-PostEnforceStableSec` | 15 | 切回 Enforcing 后保持稳定的秒数（也是验收窗口） |
| `-ResumeGhostRoot` | 关 | 复用已有 GhostLock root（要求当前 Permissive 且 127.0.0.1:34567 在监听） |
| `-KeepDeviceStage` | 关 | 成功后保留设备临时目录（默认自动清理） |

首次不带参数直接双击时，结束会 `pause` 方便看结果；带参数运行则不暂停。

### 3.3 脚本执行流程

1. **资产校验**：核对 `assets/` 下 9 个文件的 SHA-256。
2. **预检**：确认机型/版本/内核/Android 14、`boot_completed=1`；默认模式要求 Enforcing、无 kernelsu、无 su。
3. **拉起 GhostLock**：以 `GL_SHELL_HOST=127.0.0.1 GL_SHELL_PORT=34567 KSU_LOADER=0` 启动 `gl_sdy`，轮询 `/proc/net/tcp` 确认 34567 监听（不依赖日志，避免 stdout 缓冲误判），并确认 `boot_id` 已被劫持、SELinux 为 Permissive。
4. **建立 root shell**：`adb forward tcp:0 tcp:34567`，通过转发端口执行 root 命令。
5. **加载 KernelSU**：复制 `ksud` 到 `/data/adb/ksud`，以 `ksud insmod kernelsu_activate.ko allow_shell=1` 加载 LKM；确认 `su -c id` 返回 `uid=0(root) ... context=u:r:ksu:s0`。
6. **安装模块**：按 `zygisksu → zygisk_lsposed → ksu_rod_fix → rod_w09_bootfix → zygisk-assistant → meta-overlayfs` 顺序执行 `ksud module install`；遇到 `Metamodule installation blocked` 会自动先做一次 `ksud late-load` 并重试（最多 4 轮）。
7. **生效模块**：`ksud late-load --package-name me.weishu.kernelsu --allow-shell`，并校验 `/data/adb/modules/ksu_rod_fix/late-load-ran.txt` 中 `boot_id`、`late_load=1`、`policy=ashmem-domain-v1.4` 均为本次启动。
8. **特性开关**：`ksud feature set shell_su_adb_only 1` + `ksud feature save`。
9. **soft-reboot 并验收**：`ksud soft-reboot`（只重启用户空间，保留内核与模块）→ 等待 `boot_completed` 经历 `0→1`、zygote/system_server 换新 PID、activity/package 服务可用、KernelSU `su` 可用、ZygiskNext `zygote_states:2` + `inject_state:1`、LSPosed `System server: connected`，稳定 15 秒后 `setenforce 1`，再确认 Enforcing 下同样条件稳定 15 秒。
10. **收尾**：打印已装模块列表、`id`、`getenforce`，输出 `ONE-CLICK ACTIVATION COMPLETE`；清理设备临时目录与 adb forward。

---

## 4. 验收标准

脚本成功时日志末尾应类似：

```
[...] [INFO] installed modules: ksu_rod_fix, meta-overlayfs, rod_w09_bootfix, zygisk-assistant, zygisk_lsposed, zygisksu
[...] [INFO] final check: enforce=Enforcing su=uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
[...] [INFO] ONE-CLICK ACTIVATION COMPLETE
```

手动复核（adb 可用时）：

```powershell
.\tools\adb.exe -s <serial> shell getenforce
.\tools\adb.exe -s <serial> shell "su -c id"
.\tools\adb.exe -s <serial> shell "su -c ls /data/adb/modules"
.\tools\adb.exe -s <serial> shell "su -c /data/adb/ksu/bin/znctl status"
.\tools\adb.exe -s <serial> shell "su -c /data/adb/modules/zygisk_lsposed/lspctl status"
.\tools\adb.exe -s <serial> shell "su -c cat /data/adb/modules/ksu_rod_fix/late-load-ran.txt"
```

预期：`Enforcing`；`uid=0 context=u:r:ksu:s0`；模块 6 个；`znctl` 有 `zygote_states:2` 与 `inject_state:1`；`lspctl` 有 `System server: connected`；`late-load-ran.txt` 的 `boot_id` 与当前 `/proc/sys/kernel/random/boot_id` 一致。

---

## 5. 重要注意事项与故障排查

- **临时 Root**：冷重启（断电/重启）后 root 消失，属正常现象；重新运行脚本即可。`ksud soft-reboot` 不会清除内核模块，不要把它当成冷重启。
- **无线调试**：`soft-reboot` 会重启 `adbd`，**无线调试端口可能变化**，原 `adb connect` 的 `IP:端口` 会失效，导致脚本在“等待恢复”阶段超时（`ReadyTimeoutSec`，默认 240 秒）。此时设备通常已完成激活，只需在无线调试页面查看新端口，重新 `adb connect IP:新端口`，用第 4 节命令确认（或看 `docs/` 外日志）。**最稳妥是使用 USB 连接执行一键脚本**。若无线模式下超时，先不要急着重跑；先连接确认状态，因为当前已处于 root/Permissive 状态时脚本预检会拒绝。
- **不要 `rmmod kernelsu`**：实测会导致设备重启。
- **SELinux**：脚本在切回 Enforcing 并稳定 15 秒后才算完成；若脚本中途异常退出，设备可能停留在 Permissive，重启即可恢复干净状态。
- **GhostLock 失败**：检查 `%TEMP%\rod-w09-oneclick-*\ghostlock-failure-tail.log`；确认已冷启动且系统版本匹配。重试前建议重启。
- **`Metamodule installation blocked`**：脚本会自动做中间 `late-load` 重试，无需手动处理。
- **LSPosed 验证**：`lspctl` 需要系统 server 已连接，一般在 soft-reboot 后 30–90 秒出现；超时会自动保存 `ready-timeout-logcat.txt` / `post-enforce-timeout-logcat.txt` 到证据目录。
- **系统更新**：Root 后不建议进行系统 OTA，可能破坏当前适配（本包仅针对 `8.1.0.188`）。

---

## 6. 被卸载系统应用的恢复（旧版 rootguard）

本版不再精简任何系统应用。如果你之前运行过带 `rod_w09_rootguard` 的旧版：

1. 若模块仍在设备上，先停用/删除：
   ```sh
   su -c "touch /data/adb/modules/rod_w09_rootguard/disable"
   su -c "rm -rf /data/adb/modules/rod_w09_rootguard"
   ```
2. 按需恢复（`pm uninstall --user 0` 不会删除数据，`install-existing` 即可恢复）：
   ```sh
   su -c "pm install-existing --user 0 <包名>"
   ```
3. 勾选清单见 `docs/系统应用恢复清单.html`（含 88 个包的中文说明、建议级别，可勾选后复制命令）。

> 单独被卸载的 OTA 包 `com.hihonor.ouc` 不在 88 个清单内，默认不建议恢复。

---

## 7. 版本与变更记录

- **ROD-W09-8.1.0.188 one-click（2026-12-29 打包）**
  - 移除 `rod_w09_rootguard` 模块及全部相关资产/步骤：**不精简系统应用**。
  - 修复 GhostLock 就绪检测：改为轮询 `/proc/net/tcp` 的 34567 监听，不再依赖有缓冲的 `gl.log`。
  - 修正 `assets/LSPosed-v2.2.3-7982-release.zip` 的期望 SHA-256。
  - 修复 adb 无输出时的空引用问题。
  - 新增 `docs/系统应用恢复清单.html`。
- 适配基线：荣耀平板 V8 Pro（ROD-W09），MagicOS / Android 14，内核 `5.10.66-android12-9-ge639f4185278`。
