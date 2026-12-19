# Node Crown · 首批游戏译文 · 核验记录

[PR #5](https://github.com/ByerN/node-games-localisation/pull/5) 由 Zhy54 于 2026-11-15（北京时间）合并。[合并版本 f54ff30](https://github.com/ByerN/node-games-localisation/commit/f54ff30973a56c589f435db000ef10777aab1e2d) · [供稿版本 21a6043](https://github.com/Zhy54/node-games-localisation-ChS/commit/21a6043327985ae6ce047f186287eef8486a9d0b)

[变更明细](CHANGELOG.md) · [修订说明](REVISION-REPORT.md) · [核验记录](QA.md)

## 文件与结构

此次只新增 `node-crown/chinese.txt`。按每行第一个等号拆分，逐条核对键及出现次序。1,683 条记录对应 1,678 个不同键，未见空值。占位符和换行转义与对应英文一致。

## 五组同键异文

同一键的最后一条生效。保留前一条便于对照英文。下表按文件顺序列出两次出现的资源值。

| 键 | 第一次 | 第二次，生效 |
| --- | --- | --- |
| `game.node.tags.names.NOT_IN_SHOP` | `商店不售` | `仅限生成` |
| `game.ui.label.tutorial-2-3` | `All affected nodes are highlighted with respective color when you hover over nodes affecting them.` | `Nodes may trigger/destroy/protect/buff/be buffed by/etc other nodes as specified in their description.` |
| `game.ui.label.skip` | `Skip Level` | `Skip` |
| `game.crowns.perc.mixer.2` | `All of the starting nodes, tags draw probability and goals from selected crowns are mixed.` | `All of the starting nodes, tags draw probability and goals are mixed.` |
| `game.crowns.perc.demo-mixer.1` | `由完整版中的 2 个随机王冠混合而成。` | `由完整版中的 2 个随机王冠混合而成。每次挑战结束后重新随机。` |

## 尚需在游戏中检查

以上核对只涉及资源文件。按钮是否截字、数值与单位如何拼接、同键内容的界面位置和中文字体显示仍需在对应游戏版本中检查。此次没有更改语言配置。
