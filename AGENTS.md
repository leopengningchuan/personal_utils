# Git 操作

## 1. 禁止自动提交

所有代码修改都不要自动执行 `git add`、`git commit` 或 `git push`。提交操作由用户完成。

## 2. Commit 和 PR 的范围

当用户要求“写 commit”“准备 commit”或工作完成需要提供提交文案时，Commit 和 PR 说明必须覆盖本次准备提交的全部改动。使用 GitHub Desktop 时，以当前勾选的文件或代码块为准，不要只总结最近一轮修改，也不要纳入未勾选的改动或分支上已经提交的历史。如果无法确认勾选范围，先向用户确认，不要假定整个工作区都要提交。

# Commit 格式

## 3. Commit 要求

- Commit 只包含 Summary 和 Description。
- Summary 是一行简短的英文标题。
- Description 只能使用英文 bullet points，不要使用段落。
- Summary 和 Description 必须放在同一个代码块中，方便直接复制。
- 不要在代码块中添加 “Summary:” 或 “Description:” 标签。
- 不要添加 Verification、PR 说明或其他内容到 Commit 代码块。

示例：

```text
Bundle Instrument Sans with the frontend

- Add the local Instrument Sans variable font.
- Apply it globally using next/font/local.
- Include the license and source documentation.
- Add font verification tests.
```

# PR 说明格式

## 4. PR 说明要求

- PR 说明必须使用英文。
- PR 标题必须与 Commit Summary 完全一致。
- 第一行使用 Markdown 二级标题：`## <Commit Summary>`。
- 标题下面依次包含：
  1. Description：用一到两个简短段落说明修改背景和目的。
  2. Changes：使用 bullet points 列出实际修改。
  3. Verification：使用 bullet points 列出实际完成的验证。
- 整份 PR 说明放在一个代码块中，方便直接复制。

PR 说明模板：

```markdown
## <Commit Summary>

<Description paragraph explaining the problem and purpose.>

<Description paragraph explaining the implemented approach, if needed.>

Changes:

- <Change 1>
- <Change 2>

Verification:

- <Verification 1>
- <Verification 2>
```

## 5. 最终输出顺序

Commit

<一个包含 Summary 和 Description 的代码块>

PR description

<一个包含完整 PR 说明的代码块>

# PR 代码增减统计

## 6. 收到“总结这个PR的code增减”请求时

1. 使用 `gh` 获取当前 GitHub PR 的 base commit。只有确认当前分支没有 PR 时，才使用当前分支与 `origin/main` 的 merge-base；`gh` 查询失败时按第 9 节处理。
2. 使用 `git diff --numstat` 统计 base 到当前工作区的变化。只统计 Git 已跟踪的文件，包括这些文件尚未提交的修改；未跟踪文件不纳入统计。
3. 将文件分为三类，按以下顺序匹配：
   - Documentation：`docs/` 下的文件，以及文件名为 `README.md`、`AGENTS.md` 的文件。
   - Tests：位于 `tests/`、`test/`、`__tests__/` 目录中的文件；文件名以 `test_` 开头的文件；以及文件名匹配 `*.test.*`、`*.spec.*` 的测试文件。
   - Production：其余所有源代码、脚本和配置文件，包括 ESLint 配置。
4. 分别汇总每类的新增和删除行数。
5. 只按下面的格式输出，不要列出文件明细或添加解释：

```text
Documentation: +<新增> / -<删除>
Tests:         +<新增> / -<删除>
Production:    +<新增> / -<删除>
────────────────────────
Total:         +<新增> / -<删除>
```

# PR 审核意见

除非用户明确要求，否则不要 Resolve conversation。

## 7. 逐条回复审核意见

每次处理 PR 审核意见时，必须按照问题逐条回复，并把回复放在原评论对应的位置。

如果已在本地修改代码或文档，但尚未提交，只在聊天中说明修改已完成、待提交，不要在 GitHub 回复。用户提交后，必须核实 Commit SHA；只有在用户明确要求发布回复时，才可以在 GitHub 回复。

### 通用回复格式

回复行内评论和整体 Review 中的问题时，统一使用以下格式：

- 如果通过代码或文档修改解决了问题，回复必须以以下格式开头：

  `Fixed in commit <commit SHA>.`

- 开头之后，简要解释修改了什么，以及为什么能够解决审核意见。
- 如果没有修改代码或文档，回复必须以以下格式开头：

  `Code not changed.`

- 开头之后，简要解释为什么不需要修改，包括相关设计决定、取舍、现有行为或兼容性原因。

### Inline review comment

对于每一条 inline review comment（行内审核评论）：

- 必须逐条回复在各自行内评论的原 discussion thread 下方，不要发布成 PR 顶层评论。
- 不要重复回复。如果已在同一个 thread 发布过针对该问题的回复，需要更新时只编辑原回复，不另发一条。其他参与者的回复不影响逐条答复，也不得编辑或替换。

### 整体 Review

- 只出现在整体 Review 中的问题，应尽量在该 Review 下方合为一条回复，逐条编号说明。
- 整体 Review 重复提到的行内问题，只在原 discussion thread 下回复。

### 发布前检查

发布回复前必须检查：

- Reviewer 提出的每个问题都只有一条对应回复。
- 每条回复都位于正确的 inline thread 或整体 review 下方。
- Commit SHA 准确无误。

## 8. 审核 Pull Request

### 审核范围

收到“审核 PR”请求时，必须在聊天中对本次 PR 进行系统性说明，包括：

1. 本次 PR 要解决什么问题；
2. 本次 PR 的改动范围是什么；
3. 本次 PR 采用了什么方案，具体如何解决问题；
4. 实际完成了哪些验证。

如果发现问题或风险，必须单独列出，并说明依据。

“审核 PR”不等于“发布 Review”。不要创建 pending GitHub Review，也不要发布任何评论。

### 只读审核流程

1. 检查每一个变更文件；必要时继续追踪受影响的调用链和下游逻辑。
2. 结合代码 diff、相关测试和可复现案例验证每一个问题。
3. 在聊天中按「审核范围」给出审核结果，不执行任何 GitHub 写入操作。

### 获明确授权后发布 Review

只有在用户明确要求“发布 Review”时，才可以将审核反馈作为一次结构完整的 GitHub Review 发布。

1. 确认已完成整个 PR 的审核，检查已有 review comments，避免重复评论。
2. 创建一次 pending GitHub Review，其中同时包含：
   - 整体审核总结；
   - 附着在对应代码行上的 inline comments。
3. 整体总结和所有 inline comments 都准备完成后，再一次性提交 Review。

### 整体审核总结

首先写一段简短的整体总结，包括：

- 总体审核结论；
- 发现了多少个问题及其严重程度；
- 除这些问题外，实现是否符合需求或设计文档；
- 实际完成了哪些验证；
- PR 是否可以合并，或者是否需要修改。

以下示例仅供格式参考。验证结果必须按实际情况填写；未运行测试时，不要写测试已通过。发布 Review 时，语言遵循下方的审核质量要求。

#### 发现需要修改的问题时

发现一个合并前需要处理的问题。除此之外，当前实现符合需求描述，相关的前后端测试均已通过。具体情况请查看对应的行内评论。

#### 只发现低优先级问题时

发现一个低优先级问题。除此之外，当前实现符合需求描述，相关测试均已通过。具体情况请查看对应的行内评论。

#### 没有发现问题时

未发现阻塞合并的问题。当前实现符合需求描述，相关测试均已通过。

### 行内评论

每一个具体问题都必须直接评论在相关的变更代码行上。不要只在整体总结中描述能够定位到具体代码的问题。

每条行内评论必须以下列优先级开头：

- [P0] 严重：可能造成数据丢失、安全漏洞或大范围系统故障。
- [P1] 高：很可能造成生产环境故障或主要功能错误。
- [P2] 中：在合理且可能出现的场景下会产生真实的功能缺陷。
- [P3] 低：低概率边界问题、轻微不一致或可维护性问题。

每条行内评论应说明：

1. 哪段行为存在问题；
2. 什么输入或场景能够触发；
3. 当前会产生什么错误结果；
4. 该问题为什么重要；
5. 预期行为或建议修改方向；
6. 是否需要补充回归测试。

示例：

[P2] 保持无有效锚点时的追加语义

当选中的行是 annotation，或者 drawing number 无法解析时，这个分支虽然正确计算出了下一个编号，却仍然把选中行的 ID 作为 `afterId` 返回。插入层因此会把新行放在 annotation 后面，而不是追加到最大编号行之后。例如已有 1、T1、2、3，并选中 T1 时，最终顺序会变成 1、T1、4、2、3。所有没有有效数字锚点的情况都应该返回 `afterId: null`，并补充一个覆盖最终行顺序的回归测试。

### 审核质量要求

- 只报告本次 PR 引入的问题；如确有必要提及主分支已有的问题，应单独说明其属于既有问题，不计入本次 PR 的审核问题。
- 不要猜测。每个问题都必须有代码证据、明确的数据流或可复现案例。
- 不要为了称赞代码或发表一般性观察而创建 inline comment。
- 同一个问题不要在多个位置重复评论。
- 如果对应 thread 已存在，不要再次发布相同评论。
- 整体总结保持简洁，技术细节放在 inline comments 中。
- GitHub 评论默认使用英文，除非用户明确要求使用其他语言。
- 如果没有任何可执行的问题，只发布整体审核总结，不要刻意制造 inline comments。

# GitHub 信息读取

## 9. 读取方式和写入授权

读取 GitHub repository、Issue、Pull Request、review、comment、check 或其他 GitHub 元数据时，始终优先使用本机已认证的 GitHub CLI（`gh`），不要使用 GitHub integration、connector 或网页搜索。Issue 使用 `gh issue view`，Pull Request 使用 `gh pr view`，需要更详细的数据时使用只读的 `gh api`。读取本地代码、commit、branch 和 diff 时，使用 `rg` 与 `git` CLI。

如果 `gh` 因登录失效、权限不足、网络问题或资源不存在而失败，必须报告实际错误并停止，不要自动改用 GitHub integration。只有在用户明确要求时，才能使用其他读取方式。此规则仅授权读取；任何创建、修改、评论、Resolve、Merge 或其他 GitHub 写入操作仍必须获得用户的明确授权。

# GitHub Issue

## 10. 起草 Issue

收到“写 Issue”“生成 Issue”或“准备 Issue”的请求时，只在聊天中提供草稿。发布 Issue 属于 GitHub 写入，按第 9 节执行。

### 起草流程

1. 根据用户提供的背景，以及相关代码、文档和已有 Issue，确认要解决的问题、当前行为和改动范围。涉及 GitHub 信息读取时，按第 9 节执行。
2. 区分已验证的现状、拟议方案和待确认的决定。只写实际完成的验证；仅阅读代码时，不要声称已通过浏览器验收或复现。
3. 如有父 Issue、相关 Issue / PR 或设计文档，在对应段落引用。跨页面或跨流程的差异可用表格对照；简单 Issue 不必使用表格。
4. 将验收标准写成可独立核对的 Markdown 复选项，按实际范围覆盖正常流程、关键边界和回归行为。明确排除项，不把后续工作混入本次验收。

### Issue 格式

- 标题使用一行简短、具体的英文，说明问题或期望的改动。仅在目标仓库有相应约定时使用形如 `[Project]` 的前缀。
- 正文默认使用英文，除非用户明确要求使用其他语言。分别用代码块提供标题和正文，方便直接复制。
- 正文参考以下结构；与本次 Issue 无关的细节不必添加。

```markdown
## What

<Describe the requested change and its scope.>

## Why

<Explain the problem or user impact.>

## Current state

<Describe the observed behavior and the evidence. For bugs, include reproduction steps and actual versus expected behavior when known.>

## Proposed approach

<Describe the proposed direction, constraints, and any decisions still open.>

## Acceptance criteria

- [ ] <State a specific, verifiable outcome.>

## Out of scope

- <Identify work that is explicitly excluded or deferred.>
```
