# CDDA · UndeadPeople Sprinkles

本项目继承自 **[UndeadPeople 图像包](https://github.com/Theawesomeboophis/UndeadPeopleTileset)**，以 Sprinkles 发行包为基础，面向《大灾变：黑暗之日》（Cataclysm: Dark Days Ahead）补绘缺失贴图、修正映射并维护模组兼容性。这里是独立维护的社区衍生版本。

This independently maintained CDDA tileset is derived from **UndeadPeople**, starting with the Sprinkles package. It adds missing sprites and maintains tile mappings for the game and its mods.

## 安装

1. 下载并解压[图像包](https://github.com/leirenzhichui/CDDA-UndeadPeople-Sprinkles/archive/refs/heads/main.zip)。关闭游戏，备份已有的同名图包和自定义贴图。
2. 将 `gfx/MSX++UnDeadPeopleEdition` 复制到游戏的 `gfx` 目录。更新时请替换整个同名图包，避免混用不同版本的图集和索引。
3. 如使用模组，从 `data/mods` 选择已安装模组的同名目录，将其中的贴图和映射文件合并进去。请保留模组原有的其他文件。
4. 启动游戏，在图形设置中启用贴图，选择 **UNDEAD_PEOPLE (NEW VERSION)**，保存并重启。图包标识为 `UNDEAD_PEOPLE_BASE`。

## 素材与变更

### 怪物贴图

已补绘 **70 种怪物、130 张贴图**，涵盖疯人、丧尸、异界生物和野生动物。其中 30 种怪物各有三款外观，游戏会等概率选用其中一款。

| 疯人与丧尸 | 动物与昆虫 | 大型异怪 |
| --- | --- | --- |
| ![疯人警察、囚犯与兽装丧尸等](gfx/MSX++UnDeadPeopleEdition/monsters_02_normal.png) | ![林鼠、鸟类、爬行动物与昆虫等](gfx/MSX++UnDeadPeopleEdition/monsters_04_normal.png) | ![恐怖无头怪、复苏缝合怪与异界猎手等](gfx/MSX++UnDeadPeopleEdition/monsters_01_large.png) |

查看[完整图集目录](gfx/MSX++UnDeadPeopleEdition/)、[游戏标识与贴图映射](gfx/MSX++UnDeadPeopleEdition/tile_config.json)或[历次变更](https://github.com/leirenzhichui/CDDA-UndeadPeople-Sprinkles/commits/main/)。

### 家具与物品

| 素材 | 游戏标识 | 变更 |
| --- | --- | --- |
| ![理发椅四向贴图](gfx/MSX++UnDeadPeopleEdition/f_barber_chair.png) 理发椅 | `f_barber_chair` | [补绘四个朝向](https://github.com/leirenzhichui/CDDA-UndeadPeople-Sprinkles/commit/b0eeba96d37954d53ea89469751ff6ee6448ffab)，每格 32 × 32 像素 |
| 马格南 | `bp_500_Magnum`<br>`overlay_wielded_bp_500_Magnum` | 修复物品和手持状态的空映射，两者均使用图包已有的 181 号贴图 |

### 原始版本

[首次提交](https://github.com/leirenzhichui/CDDA-UndeadPeople-Sprinkles/commit/e9c244034359df728af5aaf331da97de2f6bf28d) 保留了 Sprinkles 原始包的 270 个文件，包括主图包、`MshockXotto+REAL` 兼容图包和模组素材。

## 来源与致谢

感谢 UndeadPeople 原作者、历代维护者和所有美术贡献者。原有图像、配置和模组素材的创作归属保留给各自的作者。本项目从 Sprinkles 压缩包导入，未能确认该压缩包对应的上游提交。原包未附统一的许可证文件，本仓库不为继承的素材另行指定许可证。

- [UndeadPeople 图像包及安装说明](https://github.com/Theawesomeboophis/UndeadPeopleTileset)
- [上游贡献者名单](https://github.com/Theawesomeboophis/UndeadPeopleTileset/blob/master/Contributions.txt)
- [上游分拆素材库](https://github.com/Theawesomeboophis/UndeadPeopleUnpacked)
- [Cataclysm: Dark Days Ahead](https://github.com/CleverRaven/Cataclysm-DDA)
