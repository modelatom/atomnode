# 入网方式：ZeroTier 与 EasyTier

节点入网有两种通道，可同时使用；**都不配置时**自动回退 MQTT + 文件通道，任务仍可执行（吞吐与弱网表现低于虚拟组网）。

## 1. ZeroTier

1. 打开 https://www.zerotier.com/ 注册账号，登录 https://central.zerotier.com/ ；
2. 创建 Network，复制 **16 位 Network ID**；
3. （可选但推荐）在 Central 的 Account → API Access Tokens 创建 **API Token**；
4. 在控制台「入网配置」页填写 Network ID 与 API Token 并保存；
5. 节点下一次同步（约 1 分钟）自动 join，并通过 ZeroTier Central API 自动批准本节点成员——无需手工点「授权成员」。

> 没有 API Token 时，需要在 ZeroTier 控制台手工批准该成员（网络开启成员授权的情况下）。

## 2. EasyTier

1. 打开 https://et-web.console.easytier.net/ 注册并登录，创建租户 / 网络；
2. 复制网络的 **config-server 启动参数**（形如 `--config-server tcp://.../etk_xxx --secure-mode=true`），整段粘贴到「EasyTier 启动参数」；
3. 或只填 **EasyTier API Key（`etk_...`）**，平台会按默认 config-server 自动拼接；
4. 保存后节点自动加入该组的 EasyTier 网络；不同 ET 参数会为该组注册独立的 EasyTier 服务。

## 3. 按组生效

- Network ID / API Token / ET 参数都是**平台组级**配置，随组下发给该组的所有节点；
- 一台节点属于多个组时，分别按各组配置入网；
- 超级管理员可为不同组分配不同网络，实现组间隔离。

## 4. 验证

```powershell
type C:\ProgramData\AtomNode\logs\group_sync.log | findstr /i "zt join ET"
```

- `zt join ... join OK`：ZeroTier 已加入；
- `ET <组> already served by easytier`：该组 EasyTier 已在运行（幂等，不重复启动）；
- `zt api authorize failed ... forbidden`：API Token 无效或权限不足，回 Central 检查 Token。

## 5. 官方入口汇总

| 服务 | 注册 / 控制台 |
|---|---|
| ZeroTier | https://www.zerotier.com/ · https://central.zerotier.com/ |
| EasyTier | https://et-web.console.easytier.net/ |
| ModelAtom 控制台 | https://console.modelatom.cn |
