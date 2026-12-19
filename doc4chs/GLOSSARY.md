# 简中术语与适用语境

下列 61 个英语词或词组已有简中选词。前四张表列出其中 58 项，每项都能在已交付的游戏文本中找到对应实例。其余 3 项单列在后。查一个新句子时，先看它所指的对象，再查已有译例。资源键保留英文原样，便于在游戏文本中搜索。[已交付的游戏简中](https://github.com/ByerN/node-games-localisation/blob/f54ff30973a56c589f435db000ef10777aab1e2d/node-crown/chinese.txt)

## 挑战进度与结算

| 英文 | 简中 | 用在什么地方 |
| --- | --- | --- |
| run | 挑战 | 从开始到结算的一局。`game.ui.label.run-failed` 为“挑战失败”。 |
| level | 关卡 | 一场挑战包含多个关卡。进入 next level 可写“进入下一关”。difficulty level 描述难度。 |
| stage | 阶段 | 王冠进度中的阶段。与一局内的“关卡”分开。 |
| difficulty | 难度 | 设置名称，见 `game.ui.label.difficulty`。 |
| easy | 简单 | 难度选项。 |
| medium | 普通 | 难度选项。 |
| hard | 困难 | 难度选项。 |
| Money Goal | 金钱目标 | 本关需要达到的金额。 |
| Money Now | 当前金钱 | 当前持有的金额。 |
| Money Earned | 已赚取金钱 | 统计已赚得的金额。 |
| Goal Multiplier | 目标倍率 | 修饰目标数值。 |
| crystals | 水晶 | 可用于升级的资源。 |
| upgrade | 升级 | 升级操作或项目，见 `game.ui.label.upgrade`。 |
| refund | 返还 | 撤销升级时返还游戏内投入。复合操作见“返还并重抽”。 |
| limit | 上限 | 独立数值栏名，见 `game.ui.label.limit`。Money Cap 另见文末。 |

## 节点、抽取与生成

| 英文 | 简中 | 用在什么地方 |
| --- | --- | --- |
| node | 节点 | 玩家摆放、可被触发的单位。`game.ui.label.nodes` 为“节点”。 |
| Special Node | 特殊节点 | 类型名。遇到 super node 时另核其指代。 |
| tag | 标签 | 节点分类，也用于筛选。 |
| Tag Magnet | 标签吸引器 | 按标签影响抽取的工具。遗物 Magnet 单独叫“磁铁”。 |
| artifact | 遗物 | 道具类别。各件遗物另有自己的名字。 |
| reroll | 重抽 | 操作用“重抽”，额度用“重抽次数”或“重抽机会”。 |
| nearby | 附近 | 节点效果的范围。保留原文对距离的描述，不添加格数。 |
| self | 自身 | 回指施效节点。独立片段见 `game.node.description.partial-self`。 |
| protect | 保护 | 用于机制分类及对应的充能类型。 |
| transform | 转换 | 用于转换类别或动作。完整机制句要交代转换的起点与结果。 |
| Spawn Area | 生成区域 | 系统放置自动生成节点时使用的区域。 |
| blueprint | 蓝图 | 保存的区域配置。 |
| layer | 图层 | 用于区分重叠区域的上下层。 |
| priority | 优先级 | 用于安排匹配区域间的生成顺序。 |

## 资源、标签与充能

| 英文 | 简中 | 用在什么地方 |
| --- | --- | --- |
| resource | 资源 | 资源类别，见 `game.ui.label.resources`。 |
| fire | 火 | 资源名，见 `game.node-resource.names.Fire`。 |
| water | 水 | 资源名。 |
| wood | 木材 | 资源名。 |
| food | 食物 | 资源名。 |
| iron | 铁 | 资源名。节点名 Iron Ore 指另一对象。 |
| tool | 工具 | 节点标签，见 `game.node.tags.names.TOOL`。 |
| magic | 魔法 | 节点标签。 |
| charge | 充能 | 可获得、消耗或转换的机制资源。 |
| science | 科学 | 充能类型，见 `game.charges.science`。 |
| inspiration | 灵感 | 充能类型。 |
| rage | 怒气 | 充能类型。 |

## 菜单、按键与显示设置

| 英文 | 简中 | 用在什么地方 |
| --- | --- | --- |
| play | 游玩 | 菜单入口。 |
| story | 剧情 | 菜单或界面标题。 |
| skin | 外观 | 界面选项。 |
| Save Slots | 存档槽位 | 存档管理。 |
| control | 操作设置 | 设置菜单中的 Controls，见 `label.controls.rebinding`。 |
| Main Button | 主操作按钮 | 界面上的功能名称。 |
| Main Mouse Button | 鼠标主操作按钮 | 鼠标绑定选项，与固定的左右键区分。 |
| LMB | 左键 | 鼠标键位简称。 |
| LEFT MOUSE BUTTON | 鼠标左键 | 同一键位的完整说明。 |
| MMB | 中键 | 鼠标键位简称。 |
| MIDDLE MOUSE BUTTON | 鼠标中键 | 同一键位的完整说明。 |
| RMB | 右键 | 鼠标键位简称。 |
| RIGHT MOUSE BUTTON | 鼠标右键 | 同一键位的完整说明。 |
| space | 空格键 | 键盘绑定，见 `game.button.space`。表示空位的普通名词 space 应按语境处理。 |
| Screen Panning | 画面平移 | 视图移动设置。 |
| fullscreen | 全屏 | 显示设置。 |
| VSync | 垂直同步 | 显示设置。 |

## 已选用、在 PR #5 中尚未交付的用语

| 英文 | 简中 | 用在什么地方 |
| --- | --- | --- |
| Benefit Package | 效果包 | `game.ui.benefit-package-top` 的事件标题。一个效果包可包含正面和负面效果。“额外可选的效果包”增加选项，“可选择两次效果包”增加选择次数。单独出现的 Package 需看具体对象。 |
| trigger time | 触发间隔 | `game.node.description.trigger-time` 表示两次触发之间的时长。`reduced trigger time` 作效果说明时用“缩短触发间隔”。若界面显示的是调整后的时长，应把结果值与缩短量区分开。 |

`dismiss` 的操作简称已选“弃牌”，对象是当前可选的一组节点。`game.ui.label.tutorial-6-1` 和 `game.ui.label.tutorial-6-2` 在所列交付版本中仍是英文。原文只说明玩家可执行该操作，涉及补牌时机、消耗或牌的去向时，还需另有依据。

## 有实例或仍需核对的词

| 英文 | 目前能查到什么 | 需要判断什么 |
| --- | --- | --- |
| crown | 选择界面写“选择你的王冠”。 | 这是特定界面的实例。标题、王冠系列名和复合词需分别查证。 |
| Iron Ore / DARK ELF | 节点 `game.node.names.IRON` 显示“铁矿石”，标签 `game.node.tags.names.DARK ELF` 显示“暗精灵”。 | 两个实例都能用来定位同类对象。改写新节点名时先读整个专名。 |
| Money Cap | `game.ui.label.money-cap` 显示“金钱上限”。英文教程还用这个名称指可获得水晶的事件。 | 先看句子是在报数值、指界面名称，还是说明事件发生。 |
