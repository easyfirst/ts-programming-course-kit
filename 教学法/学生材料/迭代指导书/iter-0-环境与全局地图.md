# 迭代 0 · 环境与全局地图

> **周期**：1 周　**课堂**：4 学时　**课外**：6–8 小时
> **本轮不写业务代码。** 这一轮的唯一产物是：一个能跑的空项目 + 一份想清楚的验收标准。

---

## 1. 本轮目标

1. 项目能在**你自己**的电脑上启动，并且能打开 H2 控制台看到表。
2. 四个人都能往同一个仓库提交，并完成一次"分支 → PR → 合并"的演练。
3. 用**四格法**为"登录"写 3 条可判定的验收标准（这 3 条下一轮要用）。

---

## 2. 本轮不做什么

- ❌ 不写任何业务功能（没有 User 实体、没有登录页）
- ❌ 不设计数据库表（只让 Hibernate 建一张示例表，理解 Code First 即可）
- ❌ 不引入第三方依赖（Redis、Lombok 插件之外的都不要）
- ❌ 不美化页面

> 这一轮最常见的失败是"想趁机把登录也做了"。做了不加分，还会挤掉下一轮。

---

## 3. 已知风险

| 风险 | 表现 | 对策 |
|---|---|---|
| **环境黑洞**（首要） | Day 3 还起不来，之后全程追赶 | 卡 30 分钟就发群；Day 3 结束仍未跑通，直接用老师给的骨架仓库 |
| JDK 版本错 | `Unsupported class file major version` | `java -version` 必须是 17 |
| Gradle 下载慢 | 卡在 `Downloading` | 配镜像（见示例与模板 §4） |
| 端口占用 | `Port 8080 was already in use` | 换 8081，或杀掉占用进程 |
| Security 默认拦截 | 一切请求 403 / 跳登录页 | 第 0 轮先把 `anyRequest().permitAll()`，第 1 轮再收紧 |

---

## 4. 已知起点

空仓库。你可以自由建包结构，但请照《总体指导书》§4.2 的目录来——第 2 轮起会因为"包乱"付出代价。

---

## 5. 本周怎么走

| 天 | 做什么 | 完成标志 |
|---|---|---|
| **Day 1** | 装 JDK 17、VSCode（或 IDEA）、Git；配 Gradle 镜像 | `java -version`、`git --version` 都对 |
| **Day 2** | 用 start.spring.io 生成项目（依赖：Web、Thymeleaf、JPA、H2、Security）；写一个 Hello 接口，跑起来 | 浏览器访问 `/hello` 看到文字 |
| **Day 3** | 配 `application.yml` 连 H2 文件库；写一个示例实体，看表自动生成；打开 H2 控制台 | 控制台能看到表和数据 |
| **Day 4** | 小组讨论：**全局功能地图**；再花 15 分钟做一次 **grill**（一人当被盘者讲"登录要做什么"，其余三人盘问）；然后用四格法写"登录"的 AC | `docs/iter-0/acceptance.md` 有 3 条 L2 以上 + `grill.md` 1 页 |
| **Day 5** | Git 协作演练：每人一个分支、一个 PR、一次合并；写 `ai-rules.md`；打第一个 tag | 4 个 PR 已合并，`git tag` 有 `iter-0-start` |

### 5.1 Day 4 的全局地图（30 分钟小组讨论，产出 1 页）

只回答四个问题，写在 `docs/iter-0/map.md`：

1. 有哪几种角色？各自最想干的一件事是什么？
2. 系统的核心业务动作是什么？（一句话）
3. 六个轮次各交付什么？（照抄总纲的表，但用你们自己的话）
4. 哪两个地方最容易出错？（先猜，第 3 轮回来对照）

---

## 6. 本周的 AC：从这 3 条起手

环境类 AC 也要可判定。下面 3 条是**起点**，请改写成本组的措辞，并补到 3 条完整版：

| # | 起手式（还不够好） | 你要补成什么 |
|---|---|---|
| 1 | 项目能启动 | Given 已执行 `./gradlew bootRun`，When 访问 `http://localhost:8080/hello`，Then 返回 200 且页面含"Hello" |
| 2 | 数据库能连上 | Given 应用已启动，When 打开 `/h2-console` 并连接 `jdbc:h2:file:./data/alaya`，Then 能看到 `USERS` 之类的表 |
| 3 | 仓库能协作 | Given 组员 A 在自己的分支提交，When 发起 PR 并由 B 合并，Then main 上能看到该提交且 CI 为绿 |

**然后加一条"登录"的 AC**（下一轮要用，本轮只写不实现）：

```
Given 已存在用户 student1 / 123456（角色 STUDENT）
When  在登录页输入 student1 / 123456 并提交
Then  跳转到 /student/home，页面显示"你好，student1"
```

---

## 7. 必交产物与自检

| # | 产物 | 位置 |
|---|---|---|
| 1 | 3 条 AC + 1 条登录 AC | `docs/iter-0/acceptance.md` |
| 2 | 环境验收记录 | `docs/iter-0/acceptance-record.md` |
| 3 | 全局地图 | `docs/iter-0/map.md` |
| 4 | 团队 AI 规则 | `docs/team/ai-rules.md` |
| 5 | 复盘 | `docs/iter-0/retro.md` |

**自检（每条都要能拿出证据，不能只打勾）**：

- [ ] `./gradlew bootRun` 成功，附截图
- [ ] `/hello` 返回 200，附截图
- [ ] H2 控制台能看到至少 1 张表，附截图
- [ ] 4 人各有 ≥1 个已合并的 PR，附 PR 链接
- [ ] `git tag` 有 `iter-0-start`
- [ ] 3 条环境 AC 都是"给个输入能判通过/不通过"的写法
- [ ] `ai-rules.md` 有 3–5 条，不是抄的模板

---

## 8. 常见坑

| 坑 | 报错/现象 | 怎么办 |
|---|---|---|
| 用了系统 gradle | `Could not find or load main class`、版本不匹配 | 一律 `./gradlew` |
| Security 把 H2 控制台挡了 | 控制台 403 或白屏 | 第 0 轮先 permitAll；且 H2 用 iframe，需要 `frameOptions().sameOrigin()` |
| H2 文件库被锁 | `Database may be already in use` | 关掉另一个正在跑的进程；测试用内存库 `jdbc:h2:mem:` |
| 中文乱码 | 页面显示 `????` | `application.yml` 加 `server.servlet.encoding.charset: UTF-8` |
| 把 `data/` 提交了 | 仓库里出现 `.mv.db` 文件 | `.gitignore` 加 `data/`、`build/`、`.gradle/` |
| 四个人推同一个 main | 冲突不断 | 立刻改分支模型：main 只接 PR |

---

*下一轮：认证授权。开工前先读《迭代 1 指导书》，并把你写的"登录 AC"拿出来对照。*
