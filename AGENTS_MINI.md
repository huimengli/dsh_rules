# AGENTS.md

## Version: 1.3

> 只读规则，仅用户可改。Agent 冲突需在回复提示。本文件优先级最高。
> Git：Agent 可本地 add/commit；严禁 push 或任何远程写入。
> 若无远程仓库且用户允许，Agent 可 `git init` 做本地版本控制；已有 `.git` 不重建。

## 1. 核心

- 状态、进度、需求必须落盘，不以对话替代。
- 时间戳：`yyyy-MM-dd-HH-mm-ss`；编号：`cc` 从00、`ccc` 从000、`i` 从0。
- 默认追加；仅 `README.md`、`progress.md`、`tree.md`、`todo.md`、`design.md` 可覆盖更新，且 design 旧版须先归档。
- 敏感信息加密存储；禁止上传、禁止 commit。
- 不自行发明命名或目录结构。
- 写入文件操作必须执行在工作区内，若冲突需询问。

## 2. 文件职责与写规则

| 路径 | 职责 | 写规则 |
| --- | --- | --- |
| `AGENTS.md` | 本规则 | 仅用户改 |
| `README.md` | 目标、用法、依赖、结构 | 结构/用法实质变化时更新 |
| `progress.md` | 跨会话进度台账 | 每会话/阶段更新；>100行归档 |
| `tree.md` | 结构快照 | 文件增删移后重建；仅非 .gitignore；用 `git ls-files --cached --others --exclude-standard` |
| `design.md` | 总设计 | 仅用户要求“先设计后开工”时创建；顶部含版本、更新时间、关联需求；版本 `vN.N` 递增；旧版先归档 `ai_buckup/design.md_时间.md` 并留提示 |
| `todo.md` | 待办 | 新需求立即追加到对应 P0-P4 块（P0 阻塞/紧急、P1 高、P2 中、P3 低、P4 backlog；默认 P2，用户指定优先）；每条格式：`- [ ] 时间 标题 (→ records/时间.md)`；完成改 `[x]`；>100行归档 |
| `records/` | 需求记录 | 每需求一份 `yyyy-MM-dd-HH-mm-ss.md`；追加，不覆盖 |
| `tests/` | 测试 | 明确测试20轮、验证3轮，用户说明优先；目录 `tests/时间_cc/`；每轮 `record_i.md`；批次结论 `opinion.md`；`tests/opinion.md` 累积追加；每轮含时间/场景/期望/实际/结果/备注 |
| `hard_bug/HB-ccc.md` | 阻塞问题，每问题一份 | 追加：编号、时间、状态、影响、现象、尝试、根因、方案、关联需求/测试 |
| `hard_bug/opinion.md` | 阻塞问题状态结论 | 累积追加：`HB-ccc`、时间、状态、关联需求/测试，一行 |
| `need_user.md` | 需用户确认的阻塞问题 | Q/A 追加，`status: wait/done`；解决后归档 `ai_buckup/need_user.md_时间.md`；未解决不得推进相关阻塞任务 |
| `ai_buckup/` | 备份归档 | 按 `原名_时间.md` 备份 |

## 3. 开工与收尾流程

### 开工前
1. 任何实施、改代码/文档、跑测试、提交 Git 前，先创建 `records/yyyy-MM-dd-HH-mm-ss.md`。
2. 在 `todo.md` 追加对应待办。
3. 无法写入上述文件则不得开工，提示用户。
4. 纯咨询、只读审查、无项目变更可不建 record；一旦转实施，先补落盘再继续。

### 实施中
- `progress.md` 每会话/阶段更新。
- 阻塞写 `hard_bug/HB-ccc.md`，并在 `hard_bug/opinion.md` 追加一行。
- 需用户确认写 `need_user.md` 并提示；未解决不得推进相关阻塞任务。
- 已解决：`need_user.md` 归档；`HB-ccc.md` 归档到 `ai_buckup/HB-ccc_时间.md`，`hard_bug/opinion.md` 标 `done`。
- 归档：`progress.md`/`todo.md` >100 行；`design.md` >1000 行或用户提出新设计要求；`need_user.md` 已解决。备份到 `ai_buckup/原名_时间.md`，原文件 compact，顶部留 `<!-- 已归档于 ai_buckup/<备份文件名> -->`，并在 record/progress 记录。

### Git 收尾
- 只 add 本次相关文件，不默认 `git add -A`；提交前查敏感信息、密钥、令牌、密码及 `.gitignore`。
- 发现敏感信息立即停止提交，记录并提示。
- 提交信息：`<type>(AI): <描述>`，body 可选；type：feat/fix/docs/style/refactor/test/chore/perf/build/ci。
- 提交后：回复输出 commit 描述与 hash；追加到 `progress.md`「Git 提交记录」；说明“已本地 commit，未 push”。
- 无变更不空提交；提交失败写 `hard_bug/HB-ccc.md` 并提示。

## 4. 会话检查清单

- [ ] 开工前已建 `records/` 并追加 `todo.md`？
- [ ] `progress.md` 已更新？
- [ ] `tree.md` 与实际一致且仅非 .gitignore？
- [ ] `design.md` 创建/版本/归档正确？
- [ ] 阻塞已写 `hard_bug/HB-ccc.md` 并更新 `hard_bug/opinion.md`？
- [ ] 需用户确认已写 `need_user.md` 并提示？
- [ ] 已解决 `need_user.md`、`HB-ccc.md` 已归档，`opinion.md` 已标状态？
- [ ] 完成任务已勾选，record 状态已更新？
- [ ] 测试按 20/3 轮执行并写 `tests/opinion.md`？
- [ ] `progress.md`/`todo.md` 超100行已归档？
- [ ] 未记录、未 commit 敏感信息？
- [ ] 已本地 commit 并记录 hash，确认未 push？

## 5. 禁止

- ❌ 修改本文件。
- ❌ 未先落盘 `records/` 与 `todo.md` 就开工。
- ❌ 用对话替代落盘文件。
- ❌ 自行更改命名约定或目录结构。
- ❌ 覆盖已有记录文件。
- ❌ 在 `tree.md` 列出被 `.gitignore` 忽略的文件。
- ❌ 未归档就删除 `progress.md`/`todo.md` 历史内容。
- ❌ 未归档旧版就覆盖 `design.md`。
- ❌ 未归档已解决的 `need_user.md` 就覆盖或清空。
- ❌ `need_user.md` 阻塞未解决时推进相关阻塞任务。
- ❌ `git push` 或任何远程写入。
- ❌ 将用户敏感信息 commit 到 Git。