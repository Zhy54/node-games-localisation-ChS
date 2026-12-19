# Node Crown · 正式版商店页 · 核验记录

[PR #4](https://github.com/ByerN/node-games-localisation/pull/4) 由 Zhy54 于 2026-09-22（北京时间）合并。[合并版本 c558c90](https://github.com/ByerN/node-games-localisation/commit/c558c905eea9e490267311ba91b668aa15a9e31c) · [供稿版本 46b4ed7](https://github.com/Zhy54/node-games-localisation-ChS/commit/46b4ed7f93d61749bc9e883984d971bf428d1273)

[变更明细](CHANGELOG.md) · [修订说明](REVISION-REPORT.md) · [核验记录](QA.md)

## 按历史版本复核

- 比较 PR 基线和提交版本，差异只有 `store-page/node-crown-storepage.json`。
- JSON 可解析。`languages.schinese` 的五个键与英文一致，五个空值全部填入。把这五个值替换回原值后，其他语言与元数据一致。
- 逐字段核对标记、图像路径和换行。长描述的三张图及顺序与英文一致。短描述保留两行之间的一次换行。

以上记录对应仓库文件。Steam 实际排版、换行宽度和不同设备上的显示仍需对照页面检查。
