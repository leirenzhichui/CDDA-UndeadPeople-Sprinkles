# CDDA · UndeadPeople Sprinkles

本项目继承自 **[UndeadPeople 图像包](https://github.com/Theawesomeboophis/UndeadPeopleTileset)**，以 Sprinkles 发行包为基础，面向《大灾变：黑暗之日》（Cataclysm: Dark Days Ahead）补绘缺失贴图、修正映射并维护模组兼容性。这里是独立维护的社区衍生版本。

This independently maintained CDDA tileset is derived from **UndeadPeople**, starting with the Sprinkles package. It adds missing sprites and maintains tile mappings for the game and its mods.

## 安装

1. 下载并解压[图像包](https://github.com/leirenzhichui/CDDA-UndeadPeople-Sprinkles/archive/refs/heads/main.zip)。关闭游戏，备份已有的同名图包和自定义贴图。
2. 将 `gfx/MSX++UnDeadPeopleEdition` 复制到游戏的 `gfx` 目录。更新时请替换整个同名图包，避免混用不同版本的图集和索引。
3. 如使用模组，从 `data/mods` 选择已安装模组的同名目录，将其中的贴图和映射文件合并进去。请保留模组原有的其他文件。
4. 启动游戏，在图形设置中启用贴图，选择 **UNDEAD_PEOPLE (NEW VERSION)**，保存并重启。图包标识为 `UNDEAD_PEOPLE_BASE`。

## 素材与变更

[首次提交](https://github.com/leirenzhichui/CDDA-UndeadPeople-Sprinkles/commit/e9c244034359df728af5aaf331da97de2f6bf28d) 保留了 Sprinkles 原始包的 270 个文件，包括主图包、`MshockXotto+REAL` 兼容图包和模组素材。后续补绘单独提交，便于查看每次新增的图片和对应的 JSON 映射。

| 新增素材 | 游戏标识 | 规格 |
| --- | --- | --- |
| ![理发椅四向贴图](gfx/MSX++UnDeadPeopleEdition/f_barber_chair.png) 理发椅 | `f_barber_chair` | 每格 32 × 32 像素，四个朝向 |

## 来源与致谢

感谢 UndeadPeople 原作者、历代维护者和所有美术贡献者。原有图像、配置和模组素材的创作归属保留给各自的作者。本项目从 Sprinkles 压缩包导入，未能确认该压缩包对应的上游提交。原包未附统一的许可证文件，本仓库不为继承的素材另行指定许可证。

- [UndeadPeople 图像包及安装说明](https://github.com/Theawesomeboophis/UndeadPeopleTileset)
- [上游贡献者名单](https://github.com/Theawesomeboophis/UndeadPeopleTileset/blob/master/Contributions.txt)
- [上游分拆素材库](https://github.com/Theawesomeboophis/UndeadPeopleUnpacked)
- [Cataclysm: Dark Days Ahead](https://github.com/CleverRaven/Cataclysm-DDA)
