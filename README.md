# 系列教学视频产线 · Agent Skill

一个给 Claude Code / Codex 用的 skill：把多集教学视频（AI 配音 + 真实产品截图 + 多语字幕）当成代码来生产，并分批发到 YouTube、B站、抖音、小红书、视频号。

它包含：
- 开工前要和需求方定下来的事
- 每集从台词稿到成片、多语、封面、上传、定时的完整步骤
- 红线，主要是怎样避免被平台判成批量发布或 AI 托管运营
- 五个平台 2026 年 12 月实测踩到的坑（`platforms.md`）

这里只有方法和清单，没有附带代码，脚本需要按你自己的产品和工具来写。

## 安装

**Claude Code**
```bash
git clone https://github.com/coolboylcy/video-course-series-skill.git
cp -r video-course-series-skill/skills/producing-video-course-series ~/.claude/skills/
```

**Codex**
```bash
cp -r video-course-series-skill/skills/producing-video-course-series ~/.codex/skills/
```

装好后新开一个会话，说「我要做一个系列教学视频」或「把这个教程做成多集，发到各个平台」，agent 就会自动加载这个 skill。

## License
MIT
