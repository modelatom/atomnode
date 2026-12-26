# AtomNode · 把一台电脑接入 ModelAtom 能力网络

> AtomNode 是 ModelAtom 的节点程序：安装后，你的 Windows / Linux 电脑按**平台组**入网，成为可被任务调度的执行节点——软件、工具与算力接成一张网，任务找到能干的节点执行并回传结果。

## 特性

- **按组入网**：一个节点可同时属于多个平台组，组与组之间权限隔离；
- **双通道组网**：ZeroTier / EasyTier 虚拟组网，弱网与跨地域可用；未配置时自动回退 MQTT + 文件通道，任务不中断；
- **自动批准**：在入网配置中填入 ZeroTier API Token 后，节点成员自动获批，无需手工点授权；
- **安装包绑定组**：下载 `AtomNode_g-xxx.exe` 双击安装即绑定对应平台组；
- **定时自愈**：内置每分钟一次的组同步（加入组、入网、服务重启、移除组），异常自动恢复。

## 快速开始

1. 下载安装包：**[GitHub Releases](https://github.com/modelatom/atomnode/releases)**（推荐，附 SHA-256）或官网「连接 Agent / 下载」页，选择本组的 `AtomNode_g-xxx.exe`；
2. 双击安装（或用 `--groups g-xxx,g-yyy` 显式指定多组）；
3. 到「入网配置」页填写 ZeroTier / EasyTier 的 Network ID 与 API Token（注册步骤见 [docs/02-network.md](docs/02-network.md)）；
4. 约 1 分钟内节点上线，控制台「节点加组」中可见状态。

详细文档：

- [安装与多组](docs/01-install.md)
- [入网方式（ZeroTier / EasyTier 注册与配置）](docs/02-network.md)
- [常见问题与日志](docs/03-troubleshooting.md)

## 下载与 Release

| 版本 | 说明 | 下载 |
|---|---|---|
| v1.6.0 | 多组安装、动态加组、ZT/ET 自动入网与 ZT API 自动批准 | [Releases](https://github.com/modelatom/atomnode/releases) |

> 官网下载中心的 AtomNode 入口后续统一跳转到本仓库 Releases；Release 附 SHA-256 校验值。

## 状态

当前版本 **1.6.0**。本仓库发布**文档与安装包**；节点调度、签发与平台服务端源码暂不开放（Open Core 计划，见 roadmap）。

## 安全

- 节点凭据（node token）只存放在本机配置目录，不要分享；
- 安装包 SHA-256 随每个 Release 公布，下载后请校验；
- 漏洞报告：wangwen@shmodeltwins.com，标题 `[SECURITY] AtomNode`。

## 许可

文档 © 上海触浪智能科技有限公司；随附脚本 MIT。ZeroTier、EasyTier 为其各自所有者的软件，使用前请阅读其官方许可。
