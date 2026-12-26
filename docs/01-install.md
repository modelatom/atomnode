# 安装与多组

## 1. 下载

- 登录 https://console.modelatom.cn → 「连接 Agent / 下载」页 → 下载中心；
- 下载文件名形如 `AtomNode_g-xxx.exe`，**文件名即默认绑定的平台组**；
- 校验：Release 页公布 SHA-256，`certutil -hashfile CLAtomNode_Setup.exe SHA256` 对比。

> AtomNode 需要先有平台组（`g-xxx`）。没有组的账号可在控制台「我的权限」申请，管理员批准后再下载。

## 2. 安装

```powershell
# 方式一：双击下载的安装包（默认绑定文件名中的组）
.\AtomNode_g-xxx.exe

# 方式二：显式指定一个或多个组（逗号或分号分隔）
.\CLAtomNode_Setup.exe --groups g-xxx,g-yyy
```

安装器会完成：运行时部署 → 注册计划任务 → 按组向平台注册（写入组 token）→ 加入该组的 ZeroTier / EasyTier 网络。

## 3. 多组语义

- 一个节点可同时属于多个组；每个组有自己的 token 与网络配置；
- 组内任务只能调度到**属于该组**的节点；
- 超级管理员可在控制台「权限与治理 → 节点加组」中在线为节点增删组，**无需重装**；
- 移除组后节点代理立即停止该组服务；网络层成员关系按各组配置决定（见入网文档）。

## 4. 安装后验证

```powershell
# 同步任务是否注册（每分钟一次，SYSTEM 权限）
schtasks /Query /TN AtomNodeGroupSync /V | findstr /i "Task To Run Status"

# 同步日志
type C:\ProgramData\AtomNode\logs\group_sync.log
```

日志出现 `zt join <netid> rc=0 ... join OK` 或 `ET <组> already served` 即表示入网正常。

## 5. 卸载

运行安装目录的 `uninstall.cmd`（或 `uninstall.sh`），会移除计划任务与服务；组 token 留在本机配置目录，可手动删除。
