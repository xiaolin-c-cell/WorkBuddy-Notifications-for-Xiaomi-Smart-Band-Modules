# WorkBuddy 腕上桥 — AstroBox 资源仓库

Canopus 模块 `wb_bridge` 的 AstroBox 资源仓库。

| 文件 | 说明 |
| --- | --- |
| `manifest_v2.json` | AstroBox-NG 资源清单（`restype: canopus`，`id: wb_bridge`） |
| `downloads/wb_bridge-0.1.0.canopus` | 模块包（`xiaomi-band-10-3.1.28` / `xiaomi-band-10-3.1.33` 两个 target 的 ELF + 收据 + manifest） |
| `media/icon.png` | 图标 192×192 |
| `media/cover.png` | 封面 1200×800（3:2） |
| `media/preview_home.png` | 界面预览：用量卡 + AskUser 选项 |
| `media/preview_keyboard.png` | 界面预览：自绘键盘 + 二次确认发送 |

- 版本：0.1.0（version_code 1）
- 设备：`xmb10`、`xmb10nfc`（Xiaomi Smart Band 10 / 10 NFC，固件 3.1.28、3.1.33）
- 依赖：Canopus 框架 + `canopus_manager`（Canopus 模块管理器）
- 源码与编译流程：https://github.com/xiaolin-c-cell/workbuddy-wrist

## 模块做什么

快应用 `com.workbuddy.wrist` 把 WorkBuddy 的“用量 / AskUser 提问”写到 `internal://files/wb_inbox.txt`（首行标题、其余正文）；
本模块每 1 秒轮询该文件（含候选路径），内容有变化就用 `ctx->notify->post` 发系统通知。

## 安装

1. 装好 Canopus 框架与 Canopus 模块管理器（资源 `canopus_manager`）
2. AstroBox 资源页装 `.canopus` 包（或管理器里安装）
3. Canopus 模块管理器 → wb_bridge → 启用

> 说明：已完成 `canopus build` / `canopus package verify`（zero-import 校验 PASS）；尚无真机运行记录，`ctx->notify` 弹窗与 `internal://files` 落盘路径需在设备上确认。
