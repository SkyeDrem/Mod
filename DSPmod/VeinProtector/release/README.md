# 矿脉保护
一个用于《戴森球计划》的矿脉保护Mod。当矿脉的单个矿点剩余矿物数量降到保护阈值（默认1个）时停止采矿，避免矿脉枯竭影响存档上限。当前原版游戏矿物利用390级后矿物会变为0消耗，此时Mod不再进行保护，正常挖矿。

## 功能
- 普通有限固体矿点剩余矿物数量**小于等于保护阈值**时进入保护状态，阈值默认1，可在配置文件修改。
- 受保护矿点不再消耗矿物，也不再产出矿物。
- 小型采矿机和大型采矿机的速率详情会排除已保护矿点的贡献。
- 游戏内设置选项提供Mod开关。
- 可在生产统计面板把鼠标移至参考速率详情，查看已保护矿点数量和保护状态参考速率。

## 设置
进入 **设置 → 游戏 → 矿脉保护** 即可启用或禁用，默认开启。切换后立即生效，不需要重启游戏或重新载入存档。

保护阈值默认保留 1 个矿物。需要改成其它数值时，编辑配置文件 `BepInEx/config/skye.dsp.veinprotector.cfg` 的 `[Vein Protection]` 段：

```ini
ProtectedAmount = 1
```

该值表示矿点剩余矿物数量小于等于此值时停止采集，最小为 1，小于 1 的写法按 1 处理；不设上限，填入与矿脉储量接近的巨大数值会让矿机停止采集全部矿点。修改后需重启游戏生效，原油不受影响。

![中文设置界面示意图](https://raw.githubusercontent.com/SkyeDrem/Mod/main/DSPmod/VeinProtector/image/%E8%AE%BE%E7%BD%AE%E4%B8%AD%E6%96%87.png)

## 矿物利用等级与零消耗行为
Mod不直接判断科技等级，而是读取游戏当前实际的矿物资源消耗率。
当实际资源消耗率降为0时，剩余矿物数量处于保护阈值的矿点不再需要保护，被保护矿点会重新被开采，在当前原版机制下对应矿物利用390级。

## 参考速率
生产统计面板外部显示的“参考速率”保持原版计算，Mod不修改该数值。
在支持的固体矿物参考速率详情中(当鼠标移动到参考速率数值上时)，Mod额外显示：
- **已保护矿点：N**————当前统计范围内，实际绑定到矿机且被保护的矿点数量。
- **保护状态参考速率：X / min**————从原版理论参考速率中扣除受保护矿点对应的矿机贡献后，当前工厂布局的理论生产能力。
保护状态参考速率是排除受保护矿点产能后的区域理论最高产值，该信息可帮助玩家在资源消耗率降为零之前规划生产。
当保护开关关闭或资源消耗率为零时，详情扩展会隐藏，恢复原版布局。

![中文参考速率详情面板示意图](https://raw.githubusercontent.com/SkyeDrem/Mod/main/DSPmod/VeinProtector/image/%E5%8F%82%E8%80%83%E9%9D%A2%E6%9D%BF%E4%B8%AD%E6%96%87.png)

## 适用范围
Mod只处理普通有限固体矿脉。原油等其它非有限固体矿脉的生产逻辑保持原版。

## 保存与卸载
Mod不向存档写入额外的专用状态。被保护的矿点仍是游戏原生矿脉数据。关闭保护功能或卸载Mod后，这些矿点可以继续按照原版逻辑被采尽。

## 兼容性
UXAssist含有矿脉保护功能，若已安装UXAssist Mod则不再需要本Mod。

## 安装
推荐使用r2modman / Thunderstore Mod Manager，将BepInEx和VeinProtector安装到同一个文件夹，并通过Mod管理器启动游戏。
手动安装时，将 `VeinProtector.dll` 放入：`BepInEx/plugins/VeinProtector/VeinProtector.dll`
标准发布ZIP已包含 `BepInEx/plugins/VeinProtector/` 目录结构，可按该结构解压。不要在同一Profile中同时安装管理器副本和另一个手动DLL副本。

## 开发
源码和构建说明请查看 [GitHub：SkyeDrem/Mod — VeinProtector](https://github.com/SkyeDrem/Mod/tree/main/DSPmod/VeinProtector)。

## 问题反馈
反馈问题可至 [bilibili @SkyeDrem 视频评论区](https://www.bilibili.com/video/BV1uoHA67Ehu/)。

## 致谢
感谢《戴森球计划》制作组带来并持续维护这款优秀的游戏。
感谢UXAssist项目及其公开实现，为本Mod在矿脉保护机制和游戏行为分析方面提供了重要参考。
感谢BepInEx、Harmony/HarmonyX以及《戴森球计划》Mod社区提供的工具、资料与技术积累。
感谢ChatGPT，本Mod由AI协助制作。


# VeinProtector

A vein protection mod for *Dyson Sphere Program*. When an individual vein node has only the protected amount of resource remaining (1 by default), mining of that node stops to prevent vein depletion from affecting save limits. In the current vanilla game, resource consumption reaches zero at Veins Utilization level 390. At that point, the mod no longer applies protection and mining proceeds normally.

## Features

- Ordinary finite solid vein nodes enter protection when their remaining amount is **at or below the protected amount**, which defaults to 1 and can be changed in the config file.
- Protected vein nodes no longer consume resources and no longer produce resources.
- Mining rate details for both regular miners and advanced miners exclude the contribution of protected vein nodes.
- An in-game option is provided to enable or disable the mod.
- In the Production Statistics panel, hover over the Reference Rate value to view the number of protected vein nodes and the Protected-State Reference Rate.

## Configuration

Go to **Settings → Game → Vein Protection** to enable or disable the mod. It is enabled by default. Changes take effect immediately and do not require restarting the game or reloading the save.

The protected amount defaults to one remaining unit. To change it, edit the `[Vein Protection]` section of `BepInEx/config/skye.dsp.veinprotector.cfg`:

```ini
ProtectedAmount = 1
```

A vein node stops being mined once its remaining amount is at or below this value. The minimum is 1 and lower values are read as 1. There is no upper bound, so a value close to the vein reserve stops every node from being mined. Restart the game after editing. Oil is unaffected.

![English settings interface](https://raw.githubusercontent.com/SkyeDrem/Mod/main/DSPmod/VeinProtector/image/%E8%AE%BE%E7%BD%AE%E8%8B%B1%E6%96%87.png)

## Veins Utilization Level and Zero-Consumption Behavior

The mod does not directly check the technology level. Instead, it reads the game's current actual resource-consumption rate.

When the actual resource-consumption rate reaches 0, vein nodes whose remaining amount is within the protected amount no longer require protection, and previously protected nodes will resume mining. Under the current vanilla game mechanics, this corresponds to Veins Utilization level 390.

## Reference Rate

The **Reference Rate** shown in the Production Statistics panel remains calculated by the vanilla game. The mod does not modify this value.

For supported solid resources, when hovering over the Reference Rate value to open its details, the mod additionally displays:

- **Protected Vein Nodes: N** — The number of protected vein nodes within the current statistics scope that are actually connected to miners.
- **Protected-State Reference Rate: X / min** — The theoretical production capacity of the current factory layout after subtracting the miner contribution of protected vein nodes from the vanilla theoretical Reference Rate.

The Protected-State Reference Rate represents the theoretical maximum production capacity of the selected area after excluding the capacity of protected vein nodes. This information can help players plan production before the resource-consumption rate reaches zero.

When vein protection is disabled or the resource-consumption rate reaches zero, the additional details are hidden and the vanilla layout is restored.

![English Reference Rate details](https://raw.githubusercontent.com/SkyeDrem/Mod/main/DSPmod/VeinProtector/image/%E5%8F%82%E8%80%83%E9%9D%A2%E6%9D%BF%E8%8B%B1%E6%96%87.png)

## Scope

The mod only affects ordinary finite solid veins. Oil and other non-finite solid resource production systems remain unchanged from vanilla.

## Save Compatibility and Uninstalling

The mod does not write any additional mod-specific state into save files. Protected vein nodes remain standard vanilla vein data. If vein protection is disabled or the mod is uninstalled, these nodes can continue to be depleted normally according to vanilla game behavior.

## Compatibility

UXAssist includes its own vein protection feature. If you already use the UXAssist mod, you generally do not need this mod as well.

## Installation

Using **r2modman / Thunderstore Mod Manager** is recommended. Install both BepInEx and VeinProtector into the same profile, then launch the game through the mod manager.

For manual installation, place `VeinProtector.dll` at:

`BepInEx/plugins/VeinProtector/VeinProtector.dll`

The standard release ZIP already contains the `BepInEx/plugins/VeinProtector/` directory structure and can be extracted accordingly. Do not install both a mod-manager copy and a separate manually installed DLL in the same profile.

## Development
Source code and build instructions are available on [GitHub: SkyeDrem/Mod — VeinProtector](https://github.com/SkyeDrem/Mod/tree/main/DSPmod/VeinProtector).

## Bug Reports

For bug reports, please use the [bilibili video comments (@SkyeDrem)](https://www.bilibili.com/video/BV1uoHA67Ehu/).

## Acknowledgements

Thanks to the developers of *Dyson Sphere Program* for creating and continuing to maintain this excellent game.

Thanks to the UXAssist project and its publicly available implementation, which provided valuable reference material for vein protection mechanics and analysis of game behavior.

Thanks to BepInEx, Harmony/HarmonyX, and the *Dyson Sphere Program* modding community for the tools, documentation, and accumulated technical knowledge that made this project possible.

Thanks to ChatGPT. This mod was developed with AI assistance.
