# Codex小灯（V1.7）

**Codex Lamp** — a macOS menu-bar status light for Codex: see at a glance whether Codex is working, plus your real 5-hour and weekly quota remaining. Single-file Objective-C, zero dependencies, MIT licensed.

菜单栏状态灯：看着 Codex 干活，附带 Codex 真实用量显示。

![Codex小灯示意图](Codex小灯-示意图.png)

## 灯语

- 忙：绿色加粗 `C`，闪烁；面板第二行「工作中 · 本轮 0:21 · 今日 2:13」（数字绿色；闲时「闲置中 · 今日 2:13 · 今天 8 轮」）
- 闲：红色加粗 `C`，常亮；面板第二行「闲置中」
- 菜单栏格式：`C 46% 20:22 / 91%` = 5 小时剩余（+ 重置时刻）/ 本周剩余，60 秒刷新
- 5 小时额度耗尽（0%）时，菜单栏与菜单里的 `0%` **同步黄色呼吸**（同一呼吸帧，周期 2.6 秒）

## 面板长什么样

```
当前任务：示例任务         ← 第一行，整行绿字 15 半粗
工作中 · 本轮 0:21 · 今日 2:13     ← 第二行，文字白、数字绿
闲置中 · 今日 2:13 · 今天 8 轮     ← 闲时（今日累计与轮次照样可见）
────────────────────────
5小时剩余：91% · 20 分钟后重置
本周剩余：96% · 4 天 17 小时后重置
充值卡 1 张 · 到期 11月7日 06:35（北京）
────────────────────────
去Tibo 的 X 账号看看              ← 跳 @thsottiaux（额度重置第一现场）
────────────────────────
测试网速
打开 Codex
更换提示音 ▸                      ← 开关 + 16 个音源，点音名即试听并设为当前
关于 Codex小灯 ▸                  ← 版本 / 项目主页 / 问题反馈
────────────────────────
重启 Codex 小灯 🔄   ← 配「循环箭头」图标
退出 Codex小灯 ⊠    ← 配「方框叉」图标（V1.4，与 WB小灯 同款）
```

## 安装

1. 按下面「编译」一节用 clang 编出可执行文件，或从源码打包 `.app` 后拖进「应用程序」
2. **首次打开**：未做 Apple 公证，先右键 → 打开（详见 `首次打开必读.txt`）
3. 运行依赖：本机已使用过 Codex（有 `~/.codex/` 目录）；查用量需能访问 chatgpt.com

## 运行依赖

- 读取本机 `~/.codex/sessions/` 会话日志判断忙闲
- 读取 `~/.codex/auth.json`（只读，不刷新 token）调 ChatGPT 用量接口显示剩余额度
- 需要能访问 `chatgpt.com` 的网络环境
- macOS 11+（菜单图标用 SF Symbols）

## 编译

```bash
clang -fobjc-arc -framework Cocoa -framework Carbon -o Codex小灯 源码/Codex小灯.m
```

macOS 自带 clang 即可，零第三方依赖。通用二进制（arm64 + x86_64）。

> 版本号唯一来源：源码顶部 `static NSString * const kAppVersion`，菜单「关于 Codex小灯 → 版本 x.y」从这里读。
> 升版时改这一处，同时用 `plutil` 同步 `Info.plist` 的 `CFBundleShortVersionString` / `CFBundleVersion`；
> 以 `CODEX_LIGHT_DEBUG=1` 启动时会自动比对，不一致打印 `⚠️ 版本不一致，请同步！`。

## 版本历史

| 版本 | 日期 | 改动 |
|---|---|---|
| V1.7 | 2026-11-02 | 「已忙时长」改**三口径**：本轮 / 今日累计 / 今日轮次，一行显示（闲时也能看到今日累计与轮次）；今日数据落盘并跨自然日自动清零 |
| V1.6 | 2026-11-01 | 菜单加「关于 Codex小灯」区块（版本 / 项目主页 / 问题反馈）；「本周剩余」下加「充值卡」行（张数绿色加粗 + 到期时间，北京时区）；非按钮行文字统一改次级灰 |
| V1.5 | 2026-10-28 | 真修「换完提示音重启会丢」（Bundle ID 与 NSUserDefaults suite 同名，macOS 忽略该 suite → 偏好从不落盘）|
| V1.4 | 2026-10-27 | 菜单「重启 / 退出」加 SF Symbols 图标 |
| V1.3 | 2026-10-27 | 顺手修提示音偏好不落盘 |
| V1.2 | 2026-10-26 | 面板改版：第一行整行绿字加大，删除「最近活动」行 |
| V1.1 及更早 | — | 基础灯语、Codex 真实用量（5 小时 / 本周剩余）|

## 姊妹项目

- [wblight](https://github.com/GGV-007/wblight)：同款菜单栏状态灯，盯 WorkBuddy

## 项目链接

- 项目主页：<https://github.com/GGV-007/codex-lamp>
- 问题反馈：<https://github.com/GGV-007/codex-lamp/issues>

## 目录

- `源码/Codex小灯.m`：单文件 Cocoa 源码（1215 行），本包核心
- `源码/Resources/`：早期头像帧素材，当前 C 字母版暂不依赖
- `开发文档-Codex小灯.md`：完整开发文档（原理、信号地图、实测记录、内嵌源码）
- `发布版/`：打包产物（`Codex小灯.app` + 开发文档 + `_历史版本归档/`）

## 隐私

- 所有数据都只在本机读取：会话日志判断忙闲，`~/.codex/auth.json` 只读不写、不刷新 token
- 唯一的网络请求是向 ChatGPT 官方用量接口查询剩余额度，不向任何第三方服务器发送数据
- 本仓库不含任何账号、token 或个人数据；提 Issue 时也请勿贴这些内容

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

[MIT](LICENSE)
