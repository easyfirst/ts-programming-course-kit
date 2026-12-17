# 迭代 0 · 示例与模板

> 本轮的"纵切样例"不是代码，是**一条环境 AC 从文字到证据的完整走法**。
> 本轮没有业务代码可抄，这是刻意的：第 0 轮练的是"把话说清"，不是"把码写对"。

---

## 1. 纵切样例：一条环境 AC 的完整走法

### 1.1 先写成 L1（不合格）

```
项目能启动
```

问题：谁启动？怎么启动？"能启动"看到什么算成功？

### 1.2 逼成 L2

```
Given 已执行 ./gradlew bootRun 且控制台输出 "Started AlayaApplication"
When  浏览器访问 http://localhost:8080/hello
Then  返回 200，页面显示 "Hello, Alaya"
```

三处补齐：**前置状态**（已启动）、**具体动作**（访问哪个地址）、**可观察结果**（200 + 具体文字）。

### 1.3 转成可执行的验收方式

本轮还不写自动化测试（没有业务代码）。用"操作 + 证据"代替：

| 步骤 | 操作 | 证据 |
|---|---|---|
| 1 | 终端执行 `./gradlew bootRun` | 控制台截图（含 `Started ... on port 8080`） |
| 2 | 浏览器打开 `/hello` | 页面截图（含 "Hello, Alaya"） |
| 3 | 打开开发者工具 → Network | 状态码 200 的截图（可选，加分） |

### 1.4 填进验收记录表（本轮的唯一"验收"）

```markdown
| # | 验收标准（摘要） | 判定 | 证据 | 备注 |
|---|---|---|---|---|
| 1 | 启动后 /hello 返回 200 并显示 Hello, Alaya | ✅ | 截图 01-run.png / 02-hello.png | |
```

**注意"证据"列的写法**：写文件名，不写"已测试"。第 5 轮答辩时，只有文件名能被翻出来。

---

## 2. 好 / 不好对照

### 2.1 环境类

| 不好 | 为什么 | 好 |
|---|---|---|
| 数据库连上了 | 连上什么？怎么证明？ | Given 应用已启动，When 打开 `/h2-console` 并连接 `jdbc:h2:file:./data/alaya`，Then 左侧表列表含 `USERS` |
| 四人都会用 Git | 无法判定 | Given 组员 A 在 `feature/a` 提交并推送，When A 发起 PR 且 B 合并，Then main 上 `git log` 能看到该提交，CI 为绿 |

### 2.2 登录类（下一轮要用，本轮只写）

| 不好 | 为什么 | 好 |
|---|---|---|
| 用户能登录 | 谁？密码对不对？登进去看到什么？ | Given 已存在 student1（STUDENT，密码 123456），When 提交 student1/123456，Then 重定向 `/student/home`，页面含"你好，student1" |
| 密码要加密 | 加什么密？怎么知道加了？ | Given 注册新用户，When 查数据库 password 列，Then 值不等于明文，且以 `$2a$` 开头 |

### 2.3 一条"看起来很好但没法验"的（课堂讨论用）

```
Given 学生打开系统
When  点击选课
Then  选课成功
```

让学生自己找问题：Given 不是状态（没说有没有容量、有没有冲突）、When 只有一个动作但没有前提、Then 不可观察（页面变了？数据变了？）、没有异常与边界。

---

## 3. 模板（可直接复制到 `docs/`）

### 3.1 `docs/team/ai-rules.md`

```markdown
# 团队 AI 协作规则（G__）

1. 先生成测试，再生成实现；测试必须先跑红。
2. AI 生成的代码必须自己运行通过才能提交。
3. 看不懂的代码问清楚再用；解释不了的不许合并。
4. 提示词必须写清"本轮范围"和"不要改哪些文件"。
5. 每轮至少一次交叉复审，记录"采纳了什么、拒绝了什么"。

## 本轮适用范围
- 允许 AI 生成：实体、Repository、模板、测试初稿
- 必须自己写：AC、断言、错误处理、权限判断
```

> 第 5 条最后那句"必须自己写"可以按组调整，但**AC 和断言不能全交给 AI**——那是本课程要练的东西。

### 3.2 `docs/iter-0/map.md`

```markdown
# 全局功能地图

## 角色与诉求
- 学生：想尽快选到课，想知道自己选了什么、得了多少分
- 教师：想建课、看名单、录分
- 管理员：（本轮不做）

## 核心业务动作（一句话）
一个学生在一门有余量、不冲突的课上，产生一条选课记录。

## 六个轮次各交付什么（用你们自己的话）
1. 0：
2. 1：
...

## 我们猜最容易出错的两个地方
1.
2.
（第 3 轮回来对照，看猜对没有）
```

### 3.3 `docs/iter-0/acceptance-record.md`

```markdown
# 迭代 0 环境验收

- 组号：G__　日期：
- 成员：A / B / C / D

| # | 验收标准（摘要） | 判定 | 证据 | 备注 |
|---|---|---|---|---|
| 1 | 启动成功 | | 01-run.png | |
| 2 | /hello 返回 200 | | 02-hello.png | |
| 3 | H2 能看到表 | | 03-h2.png | |
| 4 | 4 人有已合并 PR | | PR 链接 ×4 | |

- 未通过项及原因：
```

### 3.4 `docs/iter-0/evidence.md`

```markdown
# 迭代 0 证据

## 环境
- JDK：`java -version` 输出 → 17.0.x
- Gradle：`./gradlew -v` → 8.x
- 启动日志：01-run.png

## Git
- 4 个 PR：链接
- 首个 tag：iter-0-start

## 环境问题与解决（至少写 1 条，这是复盘素材）
- 现象：
- 报错原文：
- 怎么解决的：
- 下次怎么避免：
```

---

## 4. 本轮专属提示

### 4.1 Gradle 下载慢

在 `~/.gradle/init.gradle`（或项目 `init.gradle`）里加国内镜像：

```groovy
allprojects {
    repositories {
        maven { url 'https://maven.aliyun.com/repository/public' }
        mavenCentral()
    }
}
```

### 4.2 第 0 轮先放开权限

`SecurityConfig` 里先写：

```java
http.authorizeHttpRequests(auth -> auth.anyRequest().permitAll())
    .csrf(csrf -> csrf.disable())
    .headers(h -> h.frameOptions(f -> f.sameOrigin()));  // H2 控制台是 iframe
```

第 1 轮再收紧成 `requestMatchers("/login","/register","/h2-console/**").permitAll().anyRequest().authenticated()`。
**先放开再收紧**，是为了让第 0 轮能验证"环境通"，不被权限问题干扰。

### 4.3 最小可跑的 Hello（手打一遍，别复制）

```java
@Controller
public class HelloController {
    @GetMapping("/hello")
    @ResponseBody
    public String hello() { return "Hello, Alaya"; }
}
```

打完之后问自己一句：`@Controller` 和 `@RestController` 有什么区别？为什么这里加 `@ResponseBody` 也能返回字符串？——这类"顺手一问"是本课程唯一要求的学习方式。

### 4.4 关于"环境验收"的一个判断

有人说"环境不算功能，随便验一下"。但第 0 轮的真实价值是：**让你第一次体验"写判据 → 拿证据 → 填记录"这个闭环**。这个闭环在功能轮里会重复 5 次，第一次走顺，后面才不别扭。
