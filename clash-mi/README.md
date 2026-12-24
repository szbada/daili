# Clash Mi（iOS）

iOS 没有官方 Clash，Clash Mi 是免费的 mihomo 内核客户端，体验最接近桌面 Clash Verge。

## 用法

1. Clash Mi 首页「我的配置」→ 右上角 + →「添加配置链接」
2. 填：https://raw.githubusercontent.com/szbada/daili/main/clash-mi/daili.yaml
3. 保存后在 App 内编辑这份配置，把 `proxy-providers` 里的占位网址换成你自己的 Clash 订阅链接（只改手机本地，订阅链接不要提交回公开仓库）
4. 回首页滑动打开连接，第一次允许添加 VPN 配置
5. 在「代理」页选节点，模式选「规则」

规则集引用本仓库 mirror 镜像（每天自动同步上游），自定义规则改 `clash-verge/custom-*.yaml`，与 Clash Verge 共用。

连上马上断开多半是 iOS 内存限制，告诉 Muse 再精简规则集。
