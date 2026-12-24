# Clash Mi（iOS）

iOS 没有官方 Clash，Clash Mi 是免费的 mihomo 内核客户端，体验最接近桌面 Clash Verge。

## 用法（本地文件导入）

Clash Mi 里没有 YAML 文本编辑器，配置链接导入后改不了文件内容，所以订阅占位要在电脑上先换好：

1. 把本目录 `daili.yaml` 下载到 Mac
2. 用文本编辑打开，把 `proxy-providers` 里的占位网址 `https://在此填你的Clash订阅链接` 换成你自己的 Clash 订阅链接，保存（保持纯文本、文件名不变）
3. 隔空投送到 iPhone，用 Clash Mi 打开导入（或在「我的配置」+ 里选本地文件）
4. 回首页滑动打开连接，第一次允许添加 VPN 配置，模式选「规则」，在「代理」页选节点

订阅链接只存在你自己的设备上，不要提交回本仓库（公开仓库）。
规则集引用本仓库 mirror 镜像（每天自动同步上游），自定义规则改 `clash-verge/custom-*.yaml`，与 Clash Verge 共用，改完 App 会自动拉取新规则。

连上马上断开多半是 iOS 内存限制，告诉 Muse 再精简规则集。
