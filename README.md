# Zhao 招聘 CV 自动化

每天把 Indeed 候选人名单同步到 Lark，并对新候选人做 CV 分析。

- 定时任务定义：`docs/scheduled-tasks/indeed-cv-daily-analysis/SKILL.md`
  （拷到 `~/.claude/scheduled-tasks/indeed-cv-daily-analysis/SKILL.md`）
- 脚本：`scripts/indeed-*.{js,mjs}`
- 环境变量：复制 `.env.example` 为 `.env` 并填写（不要提交）

## 新电脑部署
1. `git clone` 到 `~/Documents/AI_Recruitment`，Node >= 20
2. 手动放入 `.env`
3. 拷贝 SKILL.md 到 `~/.claude/scheduled-tasks/...`，路径不同则替换
4. Chrome 装 Claude in Chrome 扩展，并登录 employers.indeed.com
5. 手动跑一次任务确认，之后旧电脑停用，避免重复同步
