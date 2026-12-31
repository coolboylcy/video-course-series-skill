# 系列教学视频产线 · Agent Skill

一个给 Claude Code / Codex 用的 skill：把多集教学视频（AI 配音 + 真实产品截图 + 多语字幕）当成代码来生产，并分批发到 YouTube、B站、抖音、小红书、视频号。

核心思路：**先试播打磨，再量产**。每轮做 1 条，发到各平台，等数据定型后复盘，一轮只改一个变量（选题、开头钩子、封面标题、时长和形式），用三栏规则表（已验证 / 待验证 / 已推翻）积累经验，达到毕业标准后才批量做。

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 总原则、开工前要定的事、试播和量产两个阶段、制作要点、红线 |
| `explainer.md` | 讲解型短视频：中心思想、叙事骨架、悬念、平面图表、封面公式、配套互动作品、交付自查 |
| `iteration.md` | 看哪些数、各平台数据多久定型、基线与毕业标准、每轮怎么跑、规则表写法、选题 |
| `formats.md` | 横版、竖版多规格，字怎么才看得清（安全区、字号），繁中、日、英、阿（RTL）、西、葡各发哪些平台 |
| `templates.md` | 镜头模板库：模板元数据、12 个起步模板、动效常数、字幕、安全区、节奏、渲染前后检查、封面（从 15 个 GitHub 热门视频仓提炼） |
| `storage.md` | 项目目录约定、哪些文件可以删、容量估算 |
| `platforms.md` | YouTube、B站、抖音、小红书、视频号 2026 年 12 月实测踩到的坑 |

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
