# Node Crown · 教程、王冠攻略与商店页 · 核验记录

[PR #6](https://github.com/ByerN/node-games-localisation/pull/6) 由 Zhy54 于 2026-12-20（北京时间）合并。[合并版本 1e83f3f](https://github.com/ByerN/node-games-localisation/commit/1e83f3f20c0de47f185c6ff7646a9792258c1e9a) · [供稿版本 608ca1e](https://github.com/Zhy54/node-games-localisation-ChS/commit/608ca1ef80081bbbb32755fe9d9339b95be77d73)

[变更明细](CHANGELOG.md) · [修订说明](REVISION-REPORT.md) · [核验记录](QA.md)

## 文件核验

- `node-crown/chinese.txt` 共 1,683 条。对照键及出现次序核验，90 条由英文改为中文，累计 1,088 条与英文不同。原有中文未被改写。
- `store-page/node-crown-storepage.json` 仅修改简中 `app[content][about]`。其余四个简中字段沿用原值。
- `store-page/node-crown-demo-storepage.json` 填入全部五个简中字段。核对了 Steam 标记、图片路径和换行。两个页面均保留其他语言和元数据。
- 合并结果与供稿版本的 Git 文件树一致。语言配置不在本次变更中。

## 待实机复核

文件检查不能确认界面的实际显示。仍需在游戏中查看王冠提示、遗物说明及触发间隔与数值的拼接，并查看 Steam 正式版和试玩版页面的标题层级与图片位置。
