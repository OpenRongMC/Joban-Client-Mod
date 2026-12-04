# 常磐客户端模组（JCM）

简体中文 · [English](./README.en.md)



> [!NOTE]
> **非官方第三方移植与来源声明**：本仓库是由 **OpenRongMC** 维护的 Minecraft **26.3 Fabric** 非官方移植版，基于上游项目 **[常磐客户端模组 (Joban Client Mod)](https://github.com/DistrictOfJoban/Joban-Client-Mod)** 二次适配（修改日期：2026-11 / 2026-12）。
> - **源项目仓库**：[https://github.com/DistrictOfJoban/Joban-Client-Mod](https://github.com/DistrictOfJoban/Joban-Client-Mod)
> - **源项目作者**：LX86 & DistrictOfJoban Contributors
> - **开源协议**：完整保留上游 **[MIT 协议](./LICENSE-UPSTREAM-MIT)** 与原作者版权声明；OpenRongMC 移植版整体按 [GNU GPL-3.0](./LICENSE) 公开发布。

<p align="center"><img src="assets/JCM_logo.png" width="180" alt="JCM 标志"></p>

JCM 是 MTR 4 的车站设施扩展，为轨交场景增加更多可以使用和定制的设备。从紧急停车按钮、求助设施，到可自由定制的乘客资讯显示系统（PIDS），都可以用在站台、站厅和沿线设施中。

## RongMC 26.3 版本的改动

适配 MTR 26.3 平台层，更新资源生成和 PIDS 渲染路径。脚本工作线程会在客户端退出时清理。

## 安装

在 [GitHub Releases](https://github.com/OpenRongMC/Joban-Client-Mod/releases/tag/v2.0.0-port.1%2B26.3) 下载 **v2.0.0-port.1+26.3**。使用 Minecraft Java **26.3**、**Fabric** 和 **Java 25**。 依赖 [Fabric API](https://modrinth.com/mod/fabric-api)、[MTR](https://github.com/OpenRongMC/Minecraft-Transit-Railway)。 将发行 JAR 放进实例的 `mods/` 目录。 尽管名字含 Client Mod，它注册了世界方块，联机要在客户端和服务端都装。使用同系列的 MTR 与 JCM。

## 项目链接

- [原项目网站](https://www.joban.org/jcm)
- [上游发行](https://modrinth.com/mod/jcm)
- [上游社区](https://discord.com/invite/FNc2rgWmP2)

## 许可

上游项目采用 MIT 许可证。详见 [LICENSE](./LICENSE) 及[上游仓库](https://github.com/DistrictOfJoban/Joban-Client-Mod)。
