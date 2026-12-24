# Clash Verge

规则集来源：[Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)（29,868 星，GPL-3.0），每天自动镜像到本仓库 mirror 分支，配置引用镜像网址，原作者删库也不受影响。

## 用法

1. Clash Verge 里导入你的订阅 profile（订阅不要写进本仓库）。
2. 把 Merge 覆盖文件加到订阅上，网址：
   `https://raw.githubusercontent.com/szbada/daili/main/clash-verge/merge.yaml`
3. 策略组里选节点即可；规则集每天自动更新。

## 改规则

- 直连：改 `custom-direct.yaml`
- 走代理：改 `custom-proxy.yaml`
- 拦截：改 `custom-reject.yaml`

改完提交到本仓库，Clash Verge 更新规则集后生效。自定义规则优先级高于上游规则集。
