# 常见问题与日志

## 1. 关键路径

| 用途 | 路径 |
|---|---|
| 同步日志 | `C:\ProgramData\AtomNode\logs\group_sync.log` |
| 运行状态 | `C:\ProgramData\AtomNode\status.json` |
| 组 token | `C:\ProgramData\AtomNode\group_tokens\` |
| 组网络凭据 | `C:\ProgramData\AtomNode\group_networks\` |
| 同步任务 | 计划任务 `AtomNodeGroupSync`（SYSTEM，每 1 分钟） |

## 2. 常见问题

**Q：节点在控制台不在线？**
1. `schtasks /Query /TN AtomNodeGroupSync` 确认任务存在且未禁用；
2. 看 `group_sync.log` 最近一次时间戳是否在 1 分钟内；
3. 确认平台侧已给该节点**加组**（控制台「权限与治理 → 节点加组」）；
4. 检查节点时钟是否准确（偏差过大会导致 Token 校验失败）。

**Q：`zt join` 失败？**
- `rc=401` / `forbidden`：Network ID 或 API Token 错误，回「入网配置」核对；
- 节点未出现在成员列表：等下一次同步自动批准，或在 ZeroTier Central 手工批准；
- 本机 ZeroTier 服务未运行：检查 `ZeroTier One` 服务状态。

**Q：组内任务派不到节点？**
- 节点必须**属于该组**且在线；组内至少一个节点，且该节点有可用的执行通道（ZT / ET / MQTT 回退）；
- 查看控制台节点状态 `by_state` 是否为在线。

**Q：换机器 / 重装？**
- 下载本组安装包重装即可；旧机器在控制台移除该组后，节点 token 即失效。

**Q：卸载后残留？**
- `uninstall.cmd` 会移除任务与服务；配置目录可手动删除；组 token 删除后需重新安装或由平台重新签发。

## 3. 反馈

- 邮件：wangwen@shmodeltwins.com（标题 `[AtomNode] 问题描述`）；
- 附上：`group_sync.log` 尾部 100 行（请先检查无敏感信息）、节点组 ID、控制台截图。
