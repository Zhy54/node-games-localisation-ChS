# Node Crown · 首批游戏译文 · 修订说明

[PR #5](https://github.com/ByerN/node-games-localisation/pull/5) 由 Zhy54 于 2026-11-15（北京时间）合并。[合并版本 f54ff30](https://github.com/ByerN/node-games-localisation/commit/f54ff30973a56c589f435db000ef10777aab1e2d) · [供稿版本 21a6043](https://github.com/Zhy54/node-games-localisation-ChS/commit/21a6043327985ae6ce047f186287eef8486a9d0b)

[变更明细](CHANGELOG.md) · [修订说明](REVISION-REPORT.md) · [核验记录](QA.md)

## 几处容易混淆的译法

以下按已合并文本说明用法。新句子要结合控件和机制重新判断。

### Iron Ore → 铁矿石

`game.node.names.IRON`　这里是节点名。玩家在资源栏看到的“铁”另属资源名。

### Magnet → 磁铁

`game.artifacts.name.Magnet`　独立遗物名。机制里的 Tag Magnet 使用“标签吸引器”，两处指向的对象不同。

### Money Cap → 金钱上限

`game.ui.label.money-cap`　这条是界面名称。教程涉及事件发生条件时，仍要核对完整句子。

### Add a reroll when any node is protected (Chance: {}%) → 任意节点受到保护时，增加一次重抽机会（概率：{}%）

`game.artifacts.add-reroll-on-protect`　触发条件是任意节点受到保护。概率修饰获得一次重抽的效果。

### Refund and Reroll → 返还并重抽

`game.ui.label.refund-and-reroll`　操作包含返还和重抽，两个动作在按钮上都可见。

## 后续接续

对照英文定位仍相同的值，先分出纯参数与程序标记，再按功能补译。保留已交付的上下文差异，避免把同一单词在所有界面统一改写。
