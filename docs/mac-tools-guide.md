# macOS 使用工具指南（研究写作 / 数据分析 / 多显示器）

本指南按“对日常研究工作/写代码/多窗口切换”最有帮助的优先级整理，尽量避免重复/过时工具。

## 0) 前置：Homebrew

若未安装 Homebrew：
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

安装后建议先确认：
```bash
brew --version
```

## 1) 推荐安装清单（本机验证可用）

命令行：
```bash
brew install ripgrep
```

App（窗口/启动器/剪贴板/监控/终端）：
```bash
brew install --cask raycast rectangle maccy stats iterm2
```

可选（远程与显示器）：
```bash
brew install --cask tailscale-app rustdesk monitorcontrol
```

## 2) 必要权限（否则会“装了但不好用”）

### 2.1 Rectangle（窗口快捷键）
路径：`系统设置 → 隐私与安全性 → 辅助功能`
- 打开 `Rectangle`

### 2.2 Raycast（全局快捷键/窗口/剪贴板等扩展）
路径：`系统设置 → 隐私与安全性 → 辅助功能`
- 打开 `Raycast`

（如果你在 Raycast 里用到剪贴板历史/监听按键）：
路径：`系统设置 → 隐私与安全性 → 输入监控`
- 打开 `Raycast`

### 2.3 Maccy（剪贴板历史）
路径：`系统设置 → 隐私与安全性 → 输入监控`
- 打开 `Maccy`

（如果出现“能打开但无法粘贴/快捷键无效”，再去 `辅助功能` 也打开 Maccy）

### 2.4 RustDesk（远程控制）
路径：`系统设置 → 隐私与安全性`
- `屏幕录制`：打开 `RustDesk`
- `辅助功能`：打开 `RustDesk`

### 2.5 MonitorControl（外接显示器亮度）
通常不需要系统隐私权限，但需要显示器支持 `DDC/CI`：
- 在显示器 OSD 菜单里找到 `DDC/CI` 并设为 `On`

## 3) 每个工具怎么用（最短上手）

### 3.1 Raycast（全局启动器：找文件/开应用/切窗口/剪贴板）
默认用法：
- 呼出：`Option + Space`（可在 Raycast 设置里改）
- 直接输入应用名：`safari` / `iterm` / `system settings` → 回车
- 找文件：输入文件名关键词 → 回车
- 计算：直接输入 `12*3.5` → 回车
- 切窗口：输入 `Window Search` / `Switch Windows`
- 剪贴板：输入 `Clipboard History`（也可以给它单独设置快捷键）

建议设置：
- Raycast → Settings → 打开 `Launch at Login`

### 3.2 Rectangle（窗口分屏）
核心能力：用快捷键把当前窗口贴到左/右/最大化/居中。

使用方法：
- 打开 Rectangle（菜单栏会有图标）
- 点 Rectangle 菜单 → `Shortcuts` 查看并记住你最常用的 3 个

建议：多显示器常用“左半屏/右半屏/最大化/居中”就足够。

### 3.3 Maccy（剪贴板历史）
使用方法：
- 复制内容（`Cmd+C`）后，点菜单栏 `Maccy` 图标即可看到历史
- 设置快捷键：Maccy → Preferences → `Hotkey`

快捷键建议：
- 避免与 Raycast 冲突，可用 `Option+V` 或 `Option+Shift+V`

### 3.4 Stats（菜单栏监控）
使用方法：
- 打开 Stats → 菜单栏出现图标
- 建议先启用：`CPU`、`Memory`、`Network`

用途：
- 机器卡顿时快速判断：是否 CPU 满载、内存压力过大、网速异常。

### 3.5 iTerm2（终端：多标签/分屏）
最常用快捷键：
- 新标签：`Cmd + T`
- 竖向分屏：`Cmd + D`
- 横向分屏：`Cmd + Shift + D`

建议：一个 pane 跑 Codex/SSH，另一个 pane 跑测试/rg/git。

### 3.6 Tailscale（安全组网 VPN：远程访问前置）
用途：把多台设备放在同一个安全网络里（无需公网 IP / 不做端口转发）。

常用检查：
```bash
tailscale status
tailscale ip -4
```

### 3.7 RustDesk（远程桌面：手机端更流畅）
建议把 RustDesk 作为“手机远程控制”的主力，Tailscale+屏幕共享作为兜底。

关键设置：
- RustDesk 里开启 `无人值守访问` 并设置强密码
- 建议开启开机自启（RustDesk / 系统登录项）

隐私提示：
- 远程操作可能会唤醒显示器；若要“家里人看不到内容”，更可靠的是把显示器物理关机，或用 MonitorControl 把外接屏亮度调到 0。

### 3.8 MonitorControl（外接屏亮度/音量）
用途：让键盘亮度键也能调外接显示器（macOS 原生通常不行）。

要点：
- 显示器需支持 `DDC/CI` 并在 OSD 里开启
- 若仍不生效：尝试更换 HDMI/DP 线、或确认当前转接器支持 DDC/CI

## 4) 卸载（不想用了随时删）

```bash
brew uninstall --cask raycast rectangle maccy stats iterm2 rustdesk monitorcontrol tailscale-app
brew uninstall ripgrep
```

