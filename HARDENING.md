# Warp.yaml 加固版说明

本分支基于上游 `CMToolbox/Warp.yaml` 提交
`8a50289740eeac527b359b43791f9844b52cc03f`，只做供应链与注册链路加固，不改变订阅格式。

## 改动

1. **注册直连**：WARP 注册与 PATCH 只请求 `https://api.cloudflareclient.com`。
   删除全部第三方注册代理；直连失败时明确报错，不静默回退，避免 `deviceId` 与设备 token
   暴露给中间方。
2. **服务端公钥固定校验**：WireGuard peer 公钥必须等于代码内固定值；MASQUE 边缘公钥
   必须等于代码内固定值。响应不一致时拒绝保存凭证。
3. **面板随包部署**：管理页从 `public/admin/` 通过 Workers Static Assets 的 `ASSETS`
   绑定发布，`run_worker_first = true` 保证 `/admin/*` 先鉴权。不再从作者 GitHub
   `main` 分支实时加载 JS/CSS/HTML。
4. **端点固定内置**：删除远程 `ips.json` 拉取。节点端点只来自 `_worker.js` 的
   `CFG.endpoints`，随代码审查与部署版本一起固定。

## 部署

- 使用本 fork 的仓库地址部署，不要使用上游仓库的一键部署按钮。
- 必需绑定：`ADMIN`（Secret）、`KV`（KV 命名空间）、`ASSETS`（Static Assets，
  已在 `wrangler.toml` 声明）。
- 面板密码、面板地址与订阅链接都按凭证保管，不要公开分享。
- VPN Gate 住宅落地仍是志愿者公共中继；敏感账号不要选择落地节点。

## 已知取舍

- Cloudflare Workers 直连 `api.cloudflareclient.com` 可能被 Cloudflare 自身策略拦截。
  若部署后初始化注册失败，应先看面板报错并评估替代注册方式，不要直接恢复第三方代理。
- 服务端公钥固定校验意味着 Cloudflare 若轮换 WARP/MASQUE 边缘公钥，注册会失败，
  需要审查新公钥后更新代码再部署。
