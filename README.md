# daili

个人代理规则仓库，用来拉取、整理别人的规则，供自己在 Clash Verge、Quantumult X、Shadowrocket 里填本仓库网址直接使用；想改、加规则就改本仓库文件。

## 目录

- `clash-verge/` — Clash Verge（Clash / Mihomo）规则与配置片段
- `quantumult-x/` — Quantumult X 规则（filter / rewrite 等）
- `shadowrocket/` — Shadowrocket 规则与配置片段
- `规则方案.md` — 规则来源调研与同步方案

## 约定

- 本仓库公开，方便各 App 用 raw 网址拉取规则。
- 只放规则本身，绝不放订阅链接、节点信息等凭据；订阅在各 App 内单独添加。
- 每份拉取的规则注明来源（原仓库/作者链接）和拉取日期，保留原作者许可。
- 上游规则定时同步，自己的修改放 custom/，互不覆盖。

## 软件下载

### V2Ray（v2fly/v2ray-core）

- 原仓库：https://github.com/v2fly/v2ray-core
- 最新版发布页：https://github.com/v2fly/v2ray-core/releases/latest
- 全部版本：https://github.com/v2fly/v2ray-core/releases

收藏于 2026-12-24，当时最新版 v5.53.0（2026-08-02 发布）常用平台直达：

- macOS（Apple 芯片）：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-macos-arm64-v8a.zip
- macOS（Intel 芯片）：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-macos-64.zip
- Windows 64 位：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-windows-64.zip
- Linux 64 位：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-linux-64.zip
- Android arm64：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-android-arm64-v8a.zip

## 已拉取的来源

| 来源 | 方式 | 日期 |
| --- | --- | --- |
| [v2fly/v2ray-core](https://github.com/v2fly/v2ray-core) | 收藏原版发布页（见上「软件下载」） | 2026-12-24 |

### iOS 上的 Clash（2026-12-24 查）

iOS 没有官方 Clash / Clash Verge，能用 Clash 订阅的客户端：

- **Clash Mi**（免费，开发者 Supernova Nebula LLC）：mihomo 内核、直接运行 YAML 配置，体验最接近桌面 Clash Verge，首选。
- **Stash**（付费约 5.99 美元，开发者 Stash Networks Limited）：完整适配 Clash 配置，老牌稳定。
- **Karing**（免费，开发者 Supernova Nebula LLC）：sing-box 内核，兼容 Clash 等多种订阅格式。

以上均不在中国大陆区 App Store 上架，需用其他地区 Apple 账户下载；认准开发者名称防仿冒。
