# 风禾漫行记 · Minecraft 1.21.11 Fabric 模组移植

本仓库记录风禾漫行记 R82 对四个社区模组的适配。目标环境为 Minecraft 1.21.11、Fabric Loader 0.20.1、Java 21。这是下游移植。各模组保留原作者及其许可证，构建和注册检查均在离线环境进行，尚待游戏内验收。

| 模组 | 原作者与固定版本 | 仓库中的内容 |
|---|---|---|
| 烘焙坊 Bakeries | [Bakeries Production Team · 26d3182](https://github.com/Renyigesai/bakery/tree/26d318284520e84688c69dca55955a123cc05020) | 可下载的实验 JAR 与移植源码。81 份 Java 源文件完成编译，已核验 161 份配方和 66 份机台配方。 |
| 自然之灵 Nature’s Spirit | [Team Hibiscus · a502913](https://github.com/Team-Hibiscus/NaturesSpiritFabric/tree/a50291304b703a39dd93c98ffd8abe70cf866a1d) | [本地组装方法、移植增量与 Java 源码](自然之灵/README.md)。166 份源文件完整编译，已用作者原件在本地复原实验 JAR。 |
| 沉浸式烘焙坊 Immersive Bakery | [gengyoubo · dab4e22](https://github.com/gengyoubo/ImmersiveBakery/tree/dab4e22c9e675f2852a19a88e1fd1f82f797c3ef) | 开发中。提供 Fabric 移植源码，涉及面包篮、面粉筛及烤面包机等站点。整工程尚未通过编译。 |
| 东篱南山居 Flavor Immersed Daily Argo | [HaoZDAHA · 90e2cf8](https://github.com/HaoZDAHA/Flavor-Immersed-Daily-Argo/tree/90e2cf8d5223a79271e89b13831459ec048d4bd2) | 开发中。提供新增的 Fabric 消息注册、菜单传输与渲染状态适配源码选集。整工程尚未通过编译。 |

## 原作者署名与分发

烘焙坊作者署名为 Renyigesai、1-weibai-1、NeptuneTADASHI、zhifan、gengyoubo。本次调整了目标版本注册、物品、配方、菜单与机器结算。代码采用 BSD-3-Clause，素材及其改编采用 CC BY-NC-SA 4.0，仅限非商业使用，改编素材沿用相同许可。两份许可全文随烘焙坊文件一并提供。[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

自然之灵的许可对素材、模型包与配置源码分别作了规定。组装工具直接引用使用者下载的上游原件。新增的物品模型定义引用原有贴图，公开增量未附上游贴图、音频及结构模板。Java 源码保留原文件的第三方声明。[上游许可](https://github.com/Team-Hibiscus/NaturesSpiritFabric/blob/a50291304b703a39dd93c98ffd8abe70cf866a1d/LICENSE)

沉浸式烘焙坊项目页标示 MIT。配方书等部分来自 Pocky 的 Hands-On Delight，源码包内保留了作者随项目提供的第三方说明。东篱南山居的发行页与源码元数据采用不同许可表述，当前公开件仅含单独编写的适配代码。[Immersive Bakery 许可](https://www.curseforge.com/minecraft/mc-mods/immersive-bakery/license) · [Hands-On Delight](https://github.com/Pocky-l/handson-delight) · [东篱南山居发行页](https://www.curseforge.com/minecraft/mc-mods/flavor-immersed-daily-argo)
