# Game-Anything — Guided 创作约束

本工作区每次创建新游戏，必须先提交规划方案、再出可玩样品、经用户试玩确认后才交付。

## 入口
- 新建游戏第一步：`npx --no-install ga start <dir> "<用户原话>" --mode guided`
- 之后每轮用 `npx --no-install ga next <dir>` 查看当前阶段与检查项，不跳过框架要求的验证
- 修改已有游戏：`npx --no-install ga start <existing-dir> "<用户原话>"`，再 `ga next <existing-dir>`

## 自定义闸门（框架不强制，本工作区强制）
1. 规划闸门：在写任何游戏代码之前，先给出规划方案（核心玩法、玩家的关键决策与可见后果、技术方案、3–5 分钟可玩切片范围），**等用户确认后再动手**
2. 样品闸门：首个可玩操作完成后，立即 `ga serve <dir> --json` 并把可玩链接或本地 HTML 交给用户，**等用户试玩反馈后再继续完善**
3. 迭代闸门：每轮修改都要重新给出可玩样品；未收到用户明确确认前，不得宣布完成或记录交付回执

## 框架要求一并保留
冻结 requirements.json 原话、填写 ga.json（title/genre/entry/knowledgeGoal）、
写 RUN.md、截图存 qa/shots/、运行 `ga verify <dir> --profile portfolio --level basic` 并如实保留未验证说明。

保留既有项目契约（CLAUDE.md / GEMINI.md 引用本文件）。
