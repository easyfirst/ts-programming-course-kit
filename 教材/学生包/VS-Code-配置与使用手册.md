# VS Code 配置与使用手册

> **这是什么**：学生包第四份配套件。学生卡只说"做什么"，本手册只说"怎么做"——编辑器配置、仓库与 PR、AI 与 IDE 怎么配合。
> **发法**：第 1 次课连学生单页一起发，让学生当堂配好；**不要等到第 0 轮环境卡**才发，否则第一天就有人在装插件上掉队。
> **不重复的规则**：Git 分支/commit/PR 的**规范**见《AI 时代程序设计教学样板》`学生材料/00-项目总体指导书.md` §6，本手册只写"在 VS Code 里点哪里"；评价口径见《教学大纲.md》§六。环境必装项与四个脚本见教材 `附录.md` A.1/A.3，本手册引用不重列。

---

## 一、装哪些插件

### 1.1 必装（两个）

| 插件 | 作用 | 装完怎么验 |
|---|---|---|
| **Biome**（官方扩展 `biomejs.biome`） | 保存即格式化 + lint，一个替代 ESLint + Prettier | 打开任一 `.ts` 文件，右下角状态栏出现 Biome |
| **Error Lens** | 把类型错误直接显示在出错行后面 | 故意写 `const x: number = "a"`，该行末尾立即出现红色类型说明 |

Error Lens **不装也能上课**，但第 1 章建议先开一周——你需要看见"写错的瞬间"，而不是等到跑 `pnpm check` 才知道。一周后嫌吵可以禁用。

### 1.2 不要装（三个）

| 别装 | 为什么 |
|---|---|
| Prettier | 和 Biome 抢"默认格式化器"，保存时两个都跑，互相覆盖 |
| ESLint 扩展 | 本课程不用 ESLint，lint 由 Biome 负责（见附录 A.3） |
| 任何 AI 补全类的第二个插件 | 一个 AI 入口就够（见 §四），两个会同时改文件 |

**一条判断**：装插件前先问"它会不会替我改文件"。会改的，只留一个。

---

## 二、要配哪些设置

### 2.1 `settings.json`（工作区级，放进仓库）

在项目根目录建 `.vscode/settings.json` 并提交——**全组同一份配置，不靠每个人自己的习惯**：

```json
{
  "editor.defaultFormatter": "biomejs.biome",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": { "quickfix.biome": "explicit" },
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true,
  "files.eol": "\n"
}
```

逐项说明为什么：

| 项 | 目的 | 不配的后果 |
|---|---|---|
| `defaultFormatter` = Biome | 全组格式一致，`git diff` 才看得懂 | 各人格式不同，PR 里全是空白改动 |
| `formatOnSave` | 保存即格式化，不用记命令 | 提交前才格式化，容易漏 |
| `typescript.tsdk` 指向项目 | **用项目自带的 TS 版本**，不用 VS Code 内置那套 | 编译结果和 CI 不一致——"我本地绿、CI 红"的头号原因 |
| `files.eol` = `\n` | 换行符统一（Windows 学生必配） | 整个文件被标记成"全改"，PR 爆量 |

> 第 5 项（`files.eol`）在 Windows 上尤其重要：不配的话，一个改了 3 行的文件在 PR 里可能显示 300 行全变——直接违反"PR ≤400 行"的规矩。

### 2.2 `tasks.json`（一键跑判据）

建 `.vscode/tasks.json`，把附录 A.3 的四个脚本做成可点按钮（`Ctrl+Shift+B` 跑默认任务）：

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "check · 类型",
      "type": "shell",
      "command": "pnpm check",
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": "$tsc"
    },
    {
      "label": "test · 全部测试",
      "type": "shell",
      "command": "pnpm test",
      "problemMatcher": []
    },
    {
      "label": "lint · 格式与规范",
      "type": "shell",
      "command": "pnpm lint",
      "problemMatcher": []
    },
    {
      "label": "build · 构建",
      "type": "shell",
      "command": "pnpm build",
      "problemMatcher": []
    }
  ]
}
```

**为什么用任务而不是手敲命令**：四个脚本是全书唯一口径（附录 A.3），做成任务后学生不会拼错、也不会漏跑。CI 跑的就是这四条（`install → check → lint → test`），本地任务与 CI 一一对应。

### 2.3 `launch.json`（断点调试测试）

建 `.vscode/launch.json`，能直接给某个测试打断点：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "调试当前测试文件",
      "program": "${workspaceFolder}/node_modules/vitest/vitest.mjs",
      "args": ["run", "${relativeFile}"],
      "console": "integratedTerminal",
      "skipFiles": ["<node_internals>/**"]
    }
  ]
}
```

**用法**：打开一个 `*.test.ts`，在可疑行按 `F9` 打断点，按 `F5` 启动——这是 Java 课 IDEA 单步调试在 VS Code 里的对应动作。教师指南 §四的演示 2（`forEach(async)`）用它逐行看执行顺序，效果最好。

---

## 三、怎么配仓库与 PR

> **规范来源**：分支命名、commit 格式、PR ≤400 行、每轮打 tag——全部在《AI 时代程序设计教学样板》`学生材料/00-项目总体指导书.md` §6，**本手册不重写**。本节只写 VS Code 里的操作动作。

### 3.1 第一次（组里一个人做）

1. 在 GitHub 建**私有**仓库（作业不公开），把其他人加为 collaborator——**不要共享组账号**，每人用自己的账号，否则 `git log` 分不出谁干的，评分的个人系数没依据。
2. 仓库建好后，用 VS Code 的 **Source Control → Clone Repository**，粘贴仓库 URL，选本地目录。
3. 建 `.gitignore`，至少含 `node_modules/`、`data/`、`dist/`、`.env`。**`data/` 不忽略，`.db` 文件会被提交**——这是学生卡 card-0 的第一个坑。
4. 把 §2 的三个 JSON 建好，连同 `package.json` 一起首次提交到 `main`。

### 3.2 每天（每个人做）

在 VS Code 的 **Terminal 面板**（`Ctrl+`）打开，敲样板 §6.4 的三条：

```bash
git pull --rebase
git add -A && git commit -m "feat: 选课容量校验（迭代3 AC-1，防止超卖）"
git push
```

也可以用 Source Control 面板点选文件、填 commit message——**但 message 必须带"（原因）"**，面板填空同样按规范判。

### 3.3 每轮提 PR（VS Code 界面操作）

1. 从 `main` 切分支：底部状态栏点分支名 → `Create new branch` → 按 `feature/<功能名>` 命名。
2. 做完并本地跑过 `pnpm check` + `pnpm test` 后，`git push` 时 VS Code 会提示 `Publish branch` → 点它。
3. 打开 GitHub 仓库页面 → `Compare & pull request` → 填标题（格式同 commit）→ 确认 **CI 四项全绿** → 请组内另一人 review → 合并。
4. **PR 超过 400 行就拆**（样板 §6.3）：在 VS Code 里按文件分批 `git add`，分两次 commit、两个 PR。
5. 每轮结束打 tag：`git tag iter-3-enroll && git push --tags`。

> **合并前看一眼 CI**：绿色才合。红色说明有人把判据弄坏了，先修再合——这是学生包"红了不许交"纪律在仓库层的落地。

### 3.4 私有仓的 Actions 配额

GitHub Free 的私有仓每月有 Actions 免费分钟数，并发 runner 有限；几十人集中 push 时会排队。判据是行为：**push 后 Actions 是否在合理时间内跑出红绿**。跑不出就启用降级路径（教师端定时拉取、跑同一套命令、出红绿看板），详见教材附录 A.8。**不要因为等 CI 卡住一轮。**

---

## 四、AI 与 IDE 怎么协作／切换（本节是重点）

> **背景**：这门课的代码和测试允许 AI 生成，但**循环由人摇**——人把产出搬进 IDE、运行、看第一次红、判断错在哪、决定下一步。详见教师指南 §12 和教材各章的"与 AI 协作框"。
> **一句话判据**：**第一次红必须是人亲眼看见的，改哪一行必须是人决定的，为什么这么改必须是人说得出来的。**

### 4.1 默认模式：手搓（人摇循环）

按这六步做，**每一步都不可跳过**：

**第 1 步 · 先写 AC，再找 AI**
在 `docs/iter-N/` 写验收标准（Given-When-Then）。**AC 不许让 AI 全写**——那是这门课要练的东西（模板包 §8：`ai-rules.md` 第 5 条之后那句）。
> 给 AI 的提示词必须写清"本轮范围"和"不要改哪些文件"。

**第 2 步 · 让 AI 生成测试初稿**
在 AI 聊天窗里说："按这条 AC 写测试，只写测试文件，不要改实现。" 拿到代码后——

**第 3 步 · 用"复制"，不要用"应用到文件"** ⚠️
这是本节最关键的操作：**选中 AI 的代码 → 复制 → 在 VS Code 里新建文件 → 粘贴 → 保存**。
- ✅ 用复制粘贴：你能看见自己放了什么文件、什么内容，文件树里出现了它。
- ❌ 不要用 AI 插件的 `Apply` / `Accept all` / 直接写入：文件在你没细看的情况下被改了，第一次观察点就丢了。
> 判断口诀：**粘贴要选中、要按 Ctrl+V——这个"笨动作"就是保护观察点的机制。**

**第 4 步 · 亲自跑出第一次红**
用 `Ctrl+Shift+B` 选 `test · 全部测试`（或终端 `pnpm test`）。**看红色输出**：
- 把报错原文截图或复制到 `docs/iter-N/evidence.md`；
- 时间要早于实现提交——这是评分 §6.2"Red 证据"的判据（5 分）。
> 如果测试一写就绿：说明它没测到你想要的东西，回去改断言，不是继续往下走。

**第 5 步 · 人先判断，再问 AI**
先自己回答三个问题，写进 `evidence.md`：
1. 红在哪一行？
2. 为什么会红（缺实现？断言写错？路径不对？）
3. 我打算改哪里？

**然后**才把报错原文贴给 AI："这个错怎么修？只告诉我改哪个文件、哪几行，先别改。"
拿到建议后，自己判断采纳与否——这一步的判断会进 `review.md`。

**第 6 步 · 本人粘贴实现、重跑到绿**
同第 3 步：复制 → 粘贴 → 保存 → `pnpm test`。看红转绿。**这一圈必须自己摇完**。

### 4.2 受控 agent 模式（教师允许时用）

有些轮次教师会开放"让 AI 直接改文件"。这时按四条做：

1. **要求交 diff**：让 AI 用"说明改了哪些文件、每个文件改哪几行"的方式输出，不要直接静默改完。
2. **逐块审**：在 VS Code 的 Source Control 面板点开每个改动，**逐个看 diff**，不看不懂的不要留。
3. **写理由**：在 `review.md` 写"采纳了什么、拒绝了什么、为什么"——**必须两类都有**。全是"采纳"等于没有判断，评分 §6.2 的 5 分直接归零。
4. **本人重跑**：`pnpm check` + `pnpm test`，确认绿了才提交。

### 4.3 和 CI 的分工（别搞混）

CI 是**机器守门**，不是替你摇圈的人：

| 谁 | 做什么 |
|---|---|
| **你（IDE 里）** | 第一次跑、第一次看红、判断、决定改哪里 |
| **AI** | 生成候选、提修改建议、**不自己改到绿** |
| **CI** | 每次 push 后跑全套（install → check → lint → test），防止已经绿的东西变红 |

看到 CI 红灯时：AI 可以**提建议**，但**不许让它自己改到绿**。你先看日志判断，采纳/否决写进 `review.md`，再亲手改、亲手重跑。

### 4.4 两种模式怎么切换

| 从 | 到 | 触发条件 | 切换动作 |
|---|---|---|---|
| 手搓 | 受控 agent | 教师明确开放某一轮 | 在 `ai-rules.md` 记一行"第 N 轮开放 agent 模式" |
| 受控 agent | 手搓 | **开始新一轮 AC** | 回到 §4.1 第 1 步；上一轮的 diff 和 review 已归档 |
| 任意 | 手搓 | 解释不了某行代码 | 立刻停，把那行删回看得懂的版本 |

**最后一条是底线**：AI 写的代码"算你的"，但答辩时教师会随机指一行问"这行为什么这么写"。解释不了就扣分——不查你用没用 AI，只查你懂不懂自己提交的东西（《教学大纲.md》§6.5）。

### 4.5 一页速查（可贴显示器）

```
默认：AC 自己写 → AI 给测试 → 复制粘贴 → 亲自跑红 → 自己判断 → 粘贴实现 → 跑到绿
禁止：Apply / Accept all / AI 直接改到绿 / 第一次红没看见就往下走
agent 态：要 diff → 逐块审 → 写采纳与拒绝 → 本人重跑
切换：新一轮 AC 回手搓；解释不了就删回看得懂的版本
留证：evidence.md 存 Red；review.md 存判断；CI 红灯先看日志再决定
```

---

## 五、常见问题（VS Code 层）

| 现象 | 原因 | 动作 |
|---|---|---|
| 右下角 TS 版本和 CI 不一致 | 用了 VS Code 内置 TS | 确认 `.vscode/settings.json` 的 `typescript.tsdk`，点状态栏 TS 版本切到工作区 |
| 保存后格式没变 | Biome 没设为默认格式化器 | 检查 `defaultFormatter`，右键文件 → `Format Document With...` 选 Biome |
| PR 里整文件都变红 | 换行符不一致（Windows CRLF） | 确认 `files.eol: "\n"`，已提交的用 `git add --renormalize .` |
| `pnpm: command not found` | Node 没带 corepack | `corepack enable && corepack prepare pnpm@9 --activate`，见附录 C.0 |
| 断点不停 | 跑到内置 TS 或测试文件不对 | 用 §2.3 的 launch 配置，确认打开的是 `*.test.ts` |

> 命令报错的原文排查见教材 `附录.md` C；这里只收 VS Code 层的问题。

---

## 修订记录

| 日期 | 改动 |
|---|---|
| 2026-12-17 | 初稿：四类（插件/配置/仓库PR/AI协作）+ 常见问题；AI 协作节按六步手搓流程与受控 agent 模式写成可照做步骤，与教师指南 §12、评分 §6.2 对齐 |
