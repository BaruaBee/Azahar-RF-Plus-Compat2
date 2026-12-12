# Azahar RF Plus · Compat2

适用于 Android ARM64 的非官方兼容性测试版。基于 [Azahar RF b36570a5a](https://github.com/rfandango/azahar-rf/tree/b36570a5ad88ab60a60714a3f1634e0df85a6371)，保留 [AzaharPlus d9e6c5cb0](https://github.com/f4mrfaux/AzaharPlus/tree/d9e6c5cb0b74d966a2ebcbd0e1f066ee5b85d256) 的文件兼容与系统文件功能。目标设备为 Android 10 及以上的 ARM64 设备，优先面向 Adreno GPU。

[下载 APK 和校验文件](https://github.com/BaruaBee/Azahar-RF-Plus-Compat2/releases) · [构建与更新](tools/rf-plus/BUILD.md) · [RF 上游说明](README-RF.md) · [许可证](LICENSE.txt)

## 画面闪烁或模型消失时

进入 **设置 → 图形 → 渲染器**。两个开关默认关闭，对所有游戏可用，也可以在单个游戏的图形设置中指定。更改后退出并重新启动游戏。

| 开关 | 什么时候用 | 开销 |
| --- | --- | --- |
| 保留双遍绘制 | 相似画面被合并时可能出现闪烁或残影。先试这一项。 | 可能降低性能 |
| 关闭绘制跳过优化 | 模型或贴图仍短暂消失时再试。包含上一项的效果，同时关闭另外三项绘制优化。 | 可能明显降低性能 |

本版取消旧 Compat2 的游戏专属自动规则。以前依赖自动修复的游戏需要手动开启相应选项。未合并 Perf 系列的编译调度、显存池、纹理回收或双屏缩放改动。

## 安装与更新

- 安装前请做好游戏内存档并备份用户目录。跨版本的即时存档可能不兼容。
- 包名为 `io.github.rfandango.azahar`。与旧版同包名、同签名且版本号更高时，Android 可以覆盖更新。若提示签名冲突，请先保留原应用和数据。
- 为兼容旧测试包，本版使用 AOSP 公开测试签名。请只从本仓库 Releases 获取 APK，并对照发布页核对 SHA-256。签名本身无法证明文件来自本项目。
- 应用内更新器仍指向 RF 上游。后续 Compat2 版本请从本仓库手动下载。

## 源码与致谢

感谢 Citra、Azahar、Azahar RF 和 AzaharPlus 的贡献者。这里提供本次构建对应的源码快照和子模块引用。克隆时使用 `git clone --recursive https://github.com/BaruaBee/Azahar-RF-Plus-Compat2.git`，然后按照构建说明准备依赖。各子模块和第三方组件保留其原有许可证。
