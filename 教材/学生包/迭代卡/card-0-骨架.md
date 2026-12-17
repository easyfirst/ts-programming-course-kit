# 迭代 0 · 骨架与环境

> 1 周 ｜ 课堂 4 学时 ｜ 课外 6–8 小时 ｜ 教材 §7.8
> **这一轮不写业务功能。** 产物是：一个能跑能测的空项目 + 3 条能判定的验收标准。

---

## 1 本轮一句话

**让项目在你自己的电脑上跑起来，并且能跑测试、能推代码。**

---

## 2 你不需要做（范围外）

- ❌ 不建业务表（只放 `users` 一张，理解 schema 怎么写即可）
- ❌ 不写登录、不写选课
- ❌ 不美化页面
- ❌ 不引入额外依赖（Redis、状态库、UI 库都不要）

> 这一轮最常见的失败是"顺手把登录也做了"。做了不加分，还会挤掉下一轮。

---

## 3 已知风险

| 风险 | 表现 | 对策 |
|---|---|---|
| **环境黑洞**（首要） | 第三天还起不来 | 卡 30 分钟就发群；第三天结束仍未跑通，直接用老师的骨架仓库 |
| ESM 扩展名 | `Cannot find module './x'` | 相对导入写 `.js`（教材 §3.1.1） |
| `tsx` 不查类型 | 跑得好好的，CI 报一堆类型错 | 单独跑 `pnpm check` |
| 端口占用 | `EADDRINUSE` | `PORT` 从环境变量读，换 3001 |
| 原生模块装不上 | `better-sqlite3` 编译失败 | 装 VS Build Tools，或用 `node:sqlite` |

---

## 4 起手 AC（3 条，改写成本组措辞）

```
AC-1 能启动
Given 已执行 pnpm dev
When  访问 http://localhost:3000/health
Then  200，响应体含 "ok"

AC-2 能跑测试
Given 仓库已 clone 并 pnpm install
When  执行 pnpm test
Then  至少 1 个测试通过，退出码 0

AC-3 能协作
Given 组员 A 在 feature/a 提交并推送
When  A 发起 PR，B 合并
Then  main 上 git log 能看到该提交，CI 为绿
```

**再补一条"登录"的 AC（只写不实现，下一轮用）**：

```
Given 已存在 student1 / 123456（角色 STUDENT）
When  提交登录表单
Then  302 到 /student/home，页面含"你好，student1"
```

---

## 5 必交五件

| # | 产物 | 位置 |
|---|---|---|
| 1 | 3 条环境 AC + 1 条登录 AC | `docs/iter-0/acceptance.md` |
| 2 | 环境验收记录 | `docs/iter-0/acceptance-record.md` |
| 3 | 目录骨架说明 | `README.md`（怎么装、怎么跑、怎么测） |
| 4 | 团队 AI 规则（3–5 条） | `docs/team/ai-rules.md` |
| 5 | 复盘 | `docs/iter-0/retro.md` |

---

## 6 自检（每条都要能拿出证据，不能只打勾）

- [ ] `pnpm dev` 成功，截图（含 `listening on 3000`）
- [ ] `/health` 返回 200，截图
- [ ] `pnpm test` 通过，截图
- [ ] `pnpm check` 无错
- [ ] 4 人各有 ≥1 个已合并 PR，附链接
- [ ] 打了 tag：`iter-0-start`
- [ ] `.gitignore` 含 `node_modules/`、`data/`、`.env`、`dist/`
- [ ] 3 条 AC 都是"给个输入能判通过/不通过"的写法（不是"能跑就行"）

---

## 7 三个常见坑

| 坑 | 现象 | 怎么办 |
|---|---|---|
| 相对导入缺扩展名 | 编辑器不报错，运行时报找不到模块 | 一律写 `./x.js`，即使源文件是 `.ts` |
| 忘了 `"type": "module"` | `Cannot use import statement outside a module` | `package.json` 加 `"type": "module"` |
| 把 `data/` 提交了 | 仓库里出现 `.db` 文件 | `.gitignore` 加 `data/`，并 `git rm --cached` |

---

## 8 验收会被问的三句

1. "换一台电脑，按你的 README 能跑起来吗？"（现在就问，别等到第 5 轮）
2. "`pnpm test` 里那个测试测的是什么？"
3. "这条 AC 里的 `ok` 是谁规定的？改成 `healthy` 算不算通过？"

---

*下一轮：认证。开工前先看《迭代卡 1》，并把你写的登录 AC 拿出来对照。*
