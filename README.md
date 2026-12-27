# 产品需求与 MVP 规划｜PRD & MVP Planning

Plan product requirements and MVP scope, then produce a development spec with milestones and acceptance criteria.

有个想做的东西但不知从何下手？这个 skill 扮演产品经理，帮你把应用、个人工具、自动化、功能原型或游戏想法梳理成可开发、可阶段验收的 `SPEC.md` 实现说明书。从“我想做个 XX”开始，一起问清楚谁会用、什么时候用、第一版先跑通什么，再写成可以直接交给开发的方案。

## 这些时候可以找它

- **脑子里有画面，还说不清需求**：“我想做个整理收藏的工具，帮我完善这个产品方案。”从一次实际使用讲起，理清怎么收、怎么找、什么时候算整理好了。
- **想用 AI coding 做自己的小工具**：“帮我把每周整理账单的自动化梳理成 SPEC.md。”把输入、处理步骤和要交付的结果写清楚，让 coding agent 有东西可照着做。
- **功能越想越多，第一版迟迟开不了工**：“这些功能帮我排一排，先做一个我能用起来的版本。”确定核心路径，把后续想法放进阶段规划。
- **准备做原型或游戏**：“我想做个解谜小游戏，先帮我梳理首版玩法和验收场景。”讲清楚玩家怎么开始、怎么推进、怎样算这一版做完。
- **已有方案，想交给开发**：“帮我检查这份方案，把含糊的地方问清楚，补成 SPEC.md。”把需要开发临场猜的地方提前说透。

## 它会产出什么

- 项目一句话定义
- 目标用户和使用场景
- 核心路径
- Phase 1 最小可运行范围
- 后续阶段建议
- 明确不做的内容
- 容易失控的范围风险
- 假设和开放问题
- 场景验收测试
- 开发交接提示

## 安装

### Claude Code

```bash
git clone https://github.com/ruodou233/improve-product-plan.git ~/.claude/skills/improve-product-plan
```

### Codex / 其他 Agent

克隆到对应的 skills 目录，或在 prompt 中引用 `SKILL.md` 全文即可。

<!-- skill-support -->
<a id="skill-help"></a>

## 需要帮忙，或想给我提个建议？

我是错误乱码。这个技能免费分享给你。

如果方案写完了，开发时还有个关键问题得回来问你，我想知道漏问了哪一句。

遇到困难或想提建议，可以[在 GitHub 公开留言](https://github.com/ruodou233/improve-product-plan/issues/new)，也欢迎直接提 PR。哪怕只留一句话也行。不用 GitHub 的话，在小红书找「错误乱码」、微信公众号找「能工智人错误乱码」，或在 B 站找「若逗道人」。

不知道怎么写，就跟助手说“帮我把刚才的问题整理成给作者的留言”。先看草稿，删掉隐私再发送。只在聊天里说，我还收不到。

**[查看版本](https://github.com/ruodou233/improve-product-plan/tags)** · [更新说明](https://github.com/ruodou233/improve-product-plan/releases)　想让助手用时自动检查，可以说“以后用这个技能时，允许检查 GitHub 上的新版”。支持运行 Python 3.9+ 的助手可用技能目录里的 `python3 -I scripts/skill_update.py --online` 读取本仓库的公开版本清单，结果按仓库在本机缓存 24 小时。GitHub 能看到请求来源，脚本不上传对话或本地文件，也不会安装更新。可以说“以后不用提示，也不要检查更新”。
<!-- /skill-support -->

## 相关 Skill 推荐

- [domain-explorer](https://github.com/ruodou233/domain-explorer)：速通新领域：入门、转行、选课题，先把来龙去脉和各路说法弄明白<br>Get up to speed on a new topic through its history, competing approaches, expert debates, and practical experience.
- [de-ai-taste](https://github.com/ruodou233/de-ai-taste)：AI 写的中文一眼就能看出来？逐条找出 AI 味、给出具体修改建议，让文章、讲稿和文案读起来像你写的。<br>Review AI-written Chinese and suggest edits to remove formulaic phrasing while preserving the author's voice.

完整目录见 [GitHub 主页](https://github.com/ruodou233)。

## License

MIT
