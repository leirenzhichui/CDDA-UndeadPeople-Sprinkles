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

[本次更新](https://github.com/leirenzhichui/CDDA-UndeadPeople-Sprinkles/commit/055e58b6dd51ca7226f7c8058a75ef1ccd19ebc4)分三批为 **50 种怪物** 补齐贴图，连同变体共 **98 张**。其中 24 种怪物各有三款外观，游戏会等概率选用其中一款。

| 批次 | 原款 · 每格 32 × 32 像素 | 原款 · 每格 64 × 80 像素 |
| --- | --- | --- |
| 第一批 · 10 种 | ![催泪丧尸、脑博士等 5 种怪物](gfx/MSX++UnDeadPeopleEdition/monsters_01_normal.png) | ![恐怖无头怪、复苏缝合怪等 5 种怪物](gfx/MSX++UnDeadPeopleEdition/monsters_01_large.png) |
| 第二批 · 20 种 | ![疯人警察、疯人囚犯、兽装丧尸等 15 种怪物](gfx/MSX++UnDeadPeopleEdition/monsters_02_normal.png) | ![獠牙驼鹿、深渊恐鲨等 5 种怪物](gfx/MSX++UnDeadPeopleEdition/monsters_02_large.png) |
| 第三批 · 20 种 | ![感染版疯人警察、疯人警卫、疯人警长等 15 种怪物](gfx/MSX++UnDeadPeopleEdition/monsters_03_normal.png) | ![超巨型鲑鱼、巨型蝴蝶、无阻狂人等 5 种怪物](gfx/MSX++UnDeadPeopleEdition/monsters_03_large.png) |

<details>
<summary>查看 24 种怪物的 48 款额外外观</summary>

每行是同一种怪物的两款新造型，名称按图集从上到下排列。无阻狂人的大图格为悬浮物和阴影留出空间，人物保持普通人形的比例。

| 每格 32 × 32 像素 | 怪物名称 | 每格 64 × 80 像素 | 怪物名称 |
| --- | --- | --- | --- |
| ![19 种怪物的 38 款外观](gfx/MSX++UnDeadPeopleEdition/humanoids_normal.png) | 1. 疯人警察<br>2. 疯人警察（真菌感染）<br>3. 疯人囚犯<br>4. 脑博士<br>5. 疯人警卫（Ψ部门）<br>6. 疯人警长（Ψ部门）<br>7. 相啸魔<br>8. 裂隙行者<br>9. 风暴化身<br>10. 无尽燃火<br>11. 原子分裂者<br>12. 催泪丧尸<br>13. 兽装丧尸<br>14. 虚元丧尸<br>15. 丧尸破坏者<br>16. 虚空丧尸<br>17. 污秽暗影<br>18. 火枪鼠<br>19. NEMA认证鼠 | ![5 种怪物的 10 款外观](gfx/MSX++UnDeadPeopleEdition/humanoids_large.png) | 1. 无阻狂人<br>2. 恐怖无头怪<br>3. 复苏缝合怪<br>4. 异界猎手<br>5. 异界空隙 |

</details>

<details>
<summary>查看 50 种怪物的游戏标识、图格尺寸和外观数量</summary>

每批先列大图格，再列普通图格。每张图集内按从左到右、从上到下的顺序排列。具体映射见 [tile_config.json](gfx/MSX++UnDeadPeopleEdition/tile_config.json)。

| 批次 | 怪物名称 | 游戏标识 | 每格像素 | 外观数 |
| --- | --- | --- | --- | --- |
| 1 | 恐怖无头怪 | `mon_afs_headless_horror` | 64 × 80 | 3 |
| 1 | 复苏缝合怪 | `mon_meat_hunk` | 64 × 80 | 3 |
| 1 | 异界猎手 | `mon_nether_huntsman` | 64 × 80 | 3 |
| 1 | 异界空隙 | `mon_zombie_psi_void` | 64 × 80 | 3 |
| 1 | 月后飞蛾 | `mon_moth_titan` | 64 × 80 | 1 |
| 1 | 催泪丧尸 | `mon_zombie_tear_gasbag` | 32 × 32 | 3 |
| 1 | 脑博士 | `mon_feral_scientist_psychic` | 32 × 32 | 3 |
| 1 | 守护融合怪 | `mon_amalgamation_telekinetic_shielder` | 32 × 32 | 1 |
| 1 | 低语融合怪 | `mon_amalgamation_telepathic_distractor` | 32 × 32 | 1 |
| 1 | 变形怪单眼 | `mon_slime_ocularium` | 32 × 32 | 1 |
| 2 | 獠牙驼鹿 | `mon_tusked_moose` | 64 × 80 | 1 |
| 2 | 深渊恐鲨 | `mon_ocean_zhark` | 64 × 80 | 1 |
| 2 | 丧尸美洲驼 | `mon_zllama` | 64 × 80 | 1 |
| 2 | 帝王蝴蝶 | `mon_butterfly_titan` | 64 × 80 | 1 |
| 2 | 巨型蚰蜒 | `mon_centipede_house` | 64 × 80 | 1 |
| 2 | 疯人警察 | `mon_feral_cop` | 32 × 32 | 3 |
| 2 | 疯人囚犯 | `mon_feral_prisoner` | 32 × 32 | 3 |
| 2 | 兽装丧尸 | `mon_zombie_fursuit` | 32 × 32 | 3 |
| 2 | 虚元丧尸 | `mon_zombie_nullpsi` | 32 × 32 | 3 |
| 2 | 丧尸破坏者 | `mon_zombie_concentration_ender` | 32 × 32 | 3 |
| 2 | 风暴化身 | `mon_feral_human_electrokin3` | 32 × 32 | 3 |
| 2 | 无尽燃火 | `mon_feral_human_pyrokin3` | 32 × 32 | 3 |
| 2 | 火枪鼠 | `mon_mausketeer` | 32 × 32 | 3 |
| 2 | 战栗鹰 | `mon_fear_hawk` | 32 × 32 | 1 |
| 2 | 诡异蚂蝗 | `mon_nether_leech_lab_devourer` | 32 × 32 | 1 |
| 2 | 章鱼潜行者 | `mon_octupus_stalker` | 32 × 32 | 1 |
| 2 | 巨型蝉 | `mon_cicada` | 32 × 32 | 1 |
| 2 | 巨型衣鱼 | `mon_silverfish` | 32 × 32 | 1 |
| 2 | 大型瓢虫 | `mon_lady_bug` | 32 × 32 | 1 |
| 2 | 衰弱融合怪 | `mon_amalgamation_vitakinetic_debuffer` | 32 × 32 | 1 |
| 3 | 超巨型鲑鱼 | `mon_mutant_salmon_huge` | 64 × 80 | 1 |
| 3 | 跳跃鲑鱼 | `mon_mutant_salmon_mega` | 64 × 80 | 1 |
| 3 | 巨型蝴蝶 | `mon_butterfly_giant` | 64 × 80 | 1 |
| 3 | 巨型飞蛾 | `mon_moth_giant` | 64 × 80 | 1 |
| 3 | 无阻狂人 | `mon_feral_human_telekin3` | 64 × 80 | 3 |
| 3 | 疯人警察（真菌感染） | `mon_feral_cop_fungal_infected` | 32 × 32 | 3 |
| 3 | 疯人警卫（Ψ部门） | `mon_feral_security_psychic` | 32 × 32 | 3 |
| 3 | 疯人警长（Ψ部门） | `mon_feral_security_captain_psychic` | 32 × 32 | 3 |
| 3 | 相啸魔 | `mon_feral_human_clair3` | 32 × 32 | 3 |
| 3 | 裂隙行者 | `mon_feral_human_porter3` | 32 × 32 | 3 |
| 3 | 虚空丧尸 | `mon_zombie_blank` | 32 × 32 | 3 |
| 3 | 原子分裂者 | `mon_feral_human_photokin3` | 32 × 32 | 3 |
| 3 | 污秽暗影 | `mon_tainted_shadow` | 32 × 32 | 3 |
| 3 | 水床潜行者 | `mon_nether_cucumber` | 32 × 32 | 1 |
| 3 | 血肉呼吸者 | `mon_amalgamation_breather_hub` | 32 × 32 | 1 |
| 3 | 巨型蚁狮幼虫 | `mon_antlion_larva` | 32 × 32 | 1 |
| 3 | 隧道追猎鼠 | `mon_tunnel_rat` | 32 × 32 | 1 |
| 3 | NEMA认证鼠 | `mon_teke_mouse` | 32 × 32 | 3 |
| 3 | 雪貂 | `mon_ferret` | 32 × 32 | 1 |
| 3 | 乌鸦 | `mon_raven` | 32 × 32 | 1 |

</details>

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
