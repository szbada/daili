# daili

个人代理规则仓库，用来拉取、整理别人的规则，供自己在各客户端里引用和改。

## 目录

- `clash-verge/` — Clash Verge（Clash / Mihomo）规则与配置片段
- `quantumult-x/` — Quantumult X 规则（filter / rewrite 等）
- `shadowrocket/` — Shadowrocket 规则与配置片段

## 约定

- 每份拉取的规则注明来源（原仓库/作者链接）和拉取日期，方便日后更新对照。
- 只放规则本身，不放订阅链接、节点信息等凭据；需要引用订阅时用占位符，本地再替换。
- 仓库保持私有。

## 软件下载

收藏原作者的发布页，下载时直接去原版拿最新版，不在本仓库存安装包。

### V2Ray（v2fly/v2ray-core）

- 原仓库：https://github.com/v2fly/v2ray-core
- 最新版发布页：https://github.com/v2fly/v2ray-core/releases/latest
- 全部版本：https://github.com/v2fly/v2ray-core/releases

当前最新版 v5.53.0（2026-08-02 发布）常用平台直达：

- macOS（Apple 芯片）：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-macos-arm64-v8a.zip
- macOS（Intel 芯片）：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-macos-64.zip
- Windows 64 位：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-windows-64.zip
- Linux 64 位：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-linux-64.zip
- Android arm64：https://github.com/v2fly/v2ray-core/releases/download/v5.53.0/v2ray-android-arm64-v8a.zip

注：Fork（szbada/v2ray-core）只同步源码，不包含原作者发布的软件包；下载软件走上面的原版发布页。

## 已拉取的来源

| 来源 | 方式 | 日期 | 同步 |
| --- | --- | --- | --- |
| [v2fly/v2ray-core](https://github.com/v2fly/v2ray-core)（核心程序源码） | Fork 到 [szbada/v2ray-core](https://github.com/szbada/v2ray-core) | 2026-12-24 | 原版更新后在 Fork 页面点 Sync fork |
