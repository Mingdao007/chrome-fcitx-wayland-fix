# chrome-fcitx-wayland-fix

一个 Claude Code 技能（skill），用于诊断和修复 Ubuntu Wayland 环境下 Google Chrome 中文输入法（fcitx4 / 搜狗拼音）失效的问题。

English version: [README.md](README.md)

## 问题描述

Chrome 自动更新到 146+ 之后，fcitx4（搜狗拼音）在 Chrome 内无法输入中文，但其他应用正常。两个根因叠加：

1. **GTK4 vs fcitx4**：Chrome 146 默认使用 Wayland 原生模式 + GTK4，而 fcitx 4.2.9.8 只有 GTK2/GTK3 的 IM 模块，没有 GTK4 模块，输入法事件传不进 Chrome。
2. **chrome-flags.conf 陷阱**：`~/.config/chrome-flags.conf` 是 Arch Linux 专属机制，Ubuntu/Debian 的 Chrome `.deb` 包根本不读这个文件，写了等于没写。

## 已验证环境

| 组件 | 版本 |
|------|------|
| Ubuntu | 22.04.5 LTS (Jammy) |
| Google Chrome | 146.0.7680.164 |
| fcitx | 4.2.9.8 |
| 输入法 | 搜狗拼音 |
| 显示服务器 | GNOME on Wayland |
| 内核 | 6.8.0-85-generic |

## 仓库内容

- `chrome-fcitx-wayland-fix/`：可安装的 Claude Code 技能包
- `chrome-fcitx-wayland-fix/agents/openai.yaml`：Claude Code 元数据
- `chrome-fcitx-wayland-fix/references/diagnosis-and-fix.md`：详细根因分析和修复步骤

## 安装

1. 把 `chrome-fcitx-wayland-fix/` 复制到你的 Claude Code skills 目录。
2. 重启 Claude Code 或刷新本地 skills。
3. 在对话里以 `$chrome-fcitx-wayland-fix` 调用。

## 适用场景

你可以让 Claude Code 帮你：

- 修复 Ubuntu Wayland 下 Chrome 中文输入法失效
- 诊断 Chrome 更新后 fcitx / 搜狗拼音为什么不能用了
- 检查 `chrome-flags.conf` 在你的系统上是否真的被读取
- 通过 `.desktop` 文件覆盖强制 Chrome 走 XWayland 模式

## 修复方法

通过覆盖 `.desktop` 启动文件，强制 Chrome 在 XWayland 下运行：

```bash
cp /usr/share/applications/google-chrome.desktop \
   ~/.local/share/applications/google-chrome.desktop

sed -i 's|Exec=/usr/bin/google-chrome-stable|Exec=/usr/bin/google-chrome-stable --ozone-platform=x11|g' \
   ~/.local/share/applications/google-chrome.desktop
```

关闭所有 Chrome 窗口，从桌面重新启动即可。

## 触发示例

- `Chrome 更新后打不了中文了，其他应用正常。`
- `搜狗拼音在 Chrome 里用不了，Wayland 环境。`
- `我在 chrome-flags.conf 里加了参数但没效果。`

## 隐私边界

这个仓库只包含可移植的 skill 逻辑和参考文档，不包含私有 memory 文件、本机绝对路径，或依赖某个用户环境才能工作的工作流。

## 仓库结构

- `chrome-fcitx-wayland-fix/`：Claude Code 技能包
- `README.md`：英文说明
- `README.zh-CN.md`：中文说明
