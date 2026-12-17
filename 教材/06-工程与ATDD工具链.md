# 第 6 章 · 验收：让"对不对"变得可执行

> **本章要解决的问题**：语言会了，但"先写测试、看它红、再写实现"这件事在 TS 里怎么落地？工具链一多，学生就只剩复制粘贴。
> **读完你能**：10 分钟内搭起可跑的 ATDD 环境，并知道三层测试各测什么。

> **本章的程序设计原理（语言无关）**
> 1. 可验证性是设计出来的，不是事后补的：一个判断写不成测试，通常说明它还没想清楚。
> 2. 测试本身也需要被验证——一直绿的测试可能什么都没测。

---

## 6.1 工具链全貌（先看全图，再看细节）

```
src/            源码（TS）
tests/          测试（Vitest）
tsconfig.json   编译规则（strict 全开）
vitest.config.ts 测试配置
biome.json      格式化 + lint（一个工具，两件事）
package.json    脚本：dev / check / test / build
.github/workflows/ci.yml   推送即跑
```

**本课程只用五个工具**：`tsx`（开发）、`tsc`（检查/构建）、`vitest`（测试）、`biome`（格式/lint）、`fastify`（Web）。**不装**：ESLint + Prettier（被 biome 替代）、Jest（比 Vitest 慢且配置烦）、nodemon（被 tsx 替代）、ts-node（ESM 支持差）。

> 工具越多，"配环境"占用的学时越多。删掉一个工具，等于多出半小时讲业务。

---

## 6.2 初始化（一次，五分钟）

```bash
mkdir alaya-ts && cd alaya-ts
pnpm init
pnpm add fastify @fastify/cookie @fastify/session zod drizzle-orm better-sqlite3
pnpm add -D typescript tsx vitest @types/node @biomejs/biome
```

```json
{
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "check": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "build": "tsc",
    "lint": "biome check --write ."
  }
}
```

**`check` 必须单独跑**（第 3 章 §3.6）：`tsx` 只剥类型不检查，`vitest` 也不做完整类型检查。CI 里三个命令都要有：

```yaml
- run: pnpm check
- run: pnpm lint
- run: pnpm test
```

---

## 6.3 三层测试：各测什么，别混

| 层 | 测什么 | 工具 | 速度 | 数量占比 |
|---|---|---|---|---|
| **纯函数** | 业务规则（能不能选、分数合不合法） | Vitest | 毫秒 | 60% |
| **Service** | 编排逻辑（先查库、再判断、再写库） | Vitest + 内存仓储 | 十毫秒 | 30% |
| **HTTP** | 接口契约（状态码、响应体、Cookie） | Vitest + `app.inject()` | 几十毫秒 | 10% |

**为什么 HTTP 层只占 10%**：它慢、脆（依赖路由配置）、定位难。真正的问题大多在纯函数和编排层。但**每条 AC 至少要有一次 HTTP 层的验证**——否则你不知道"路由有没有接上"。

### 6.3.1 纯函数测试：表驱动

```typescript
import { describe, it, expect } from 'vitest';
import { decideEnroll, type State } from '../src/enrollment/decide.js';

const base: State = {
  course: { capacity: 2, enrolled: 0, schedule: 'MON-1-2' },
  current: [],
  alreadyEnrolled: false,
};

const cases: Array<[string, State, string]> = [
  ['正常选课', base, 'allow'],
  ['课程已满', { ...base, course: { ...base.course, enrolled: 2 } }, 'full'],
  ['重复选课', { ...base, alreadyEnrolled: true }, 'duplicate'],
  ['时间冲突', { ...base, current: [{ schedule: 'MON-2-3' }] }, 'conflict'],
  ['正好剩 1 个', { ...base, course: { ...base.course, enrolled: 1 } }, 'allow'],
];

describe('decideEnroll', () => {
  it.each(cases)('%s', (_name, state, expected) => {
    const d = decideEnroll({ maxCourses: 6 }, state);
    expect(d.kind === 'allow' ? 'allow' : d.reason).toBe(expected);
  });
});
```

`it.each` 让"一条 AC 一行"变成现实。**五种情况 20 行代码**，这就是第 5 章说的"判据便宜"。

### 6.3.2 Service 测试：用内存仓储，不起数据库

```typescript
class InMemoryCourseRepo implements CourseRepository {
  private store = new Map<string, Course>();
  async findById(id: CourseId) { return this.store.get(id) ?? null; }
  async save(c: Course) { this.store.set(c.id, c); }
}
```

```typescript
it('课程已满时返回 course_full，且不写入选课记录', async () => {
  const courses = new InMemoryCourseRepo();
  const enrollments = new InMemoryEnrollmentRepo();
  await courses.save(Course.restore('c1' as CourseId, '数据结构', 1, 1));

  const svc = new EnrollmentService(courses, enrollments, fixedClock);
  const r = await svc.enroll('c1' as CourseId, 's1' as StudentId);

  expect(r).toEqual({ kind: 'course_full' });
  expect(await enrollments.countActive('c1' as CourseId)).toBe(0);
});
```

**关键断言是第二行**：不只是"返回了失败"，还要"没有留下脏数据"。这是第 8 章验收时会问的。

### 6.3.3 HTTP 层：`app.inject()` 不用起端口

```typescript
import { buildApp } from '../src/app.js';

it('学生访问教师页返回 403', async () => {
  const app = await buildApp({ db: await memoryDb() });

  // 先真实登录，拿 cookie —— 不是伪造 session
  const login = await app.inject({
    method: 'POST', url: '/login',
    payload: { username: 'student1', password: '123456' },
  });
  const cookie = login.headers['set-cookie'];

  const res = await app.inject({
    method: 'GET', url: '/teacher/courses',
    headers: { cookie },
  });

  expect(res.statusCode).toBe(403);
});
```

`app.inject()` 是 Fastify 内置的"假 HTTP"：不监听端口、不走网络，但**走完整的路由、钩子、序列化**。比 `supertest` 快，也不用管端口占用。

---

## 6.4 测试数据工厂：别在测试里手写对象

```typescript
let seq = 0;

export const aCourse = (over: Partial<CourseProps> = {}): CourseProps => ({
  id: `c${++seq}`,
  name: `课程${seq}`,
  capacity: 30,
  enrolledCount: 0,
  schedule: 'MON-1-2',
  ...over,
});
```

```typescript
const course = aCourse({ capacity: 1, enrolledCount: 1 });   // 只写关心的字段
```

好处：加字段时不用改 20 个测试。**这是"测试可维护"的第一块砖。**

---

<!-- fig:fig-6-1 -->
![图 6-1 红—绿—重构，以及三个最容易偷工的地方](figures/fig-6-1.png)

> 三个红点不是流程的一部分，是学生最常偷工的三处。红点位置越常被跳过，验收时越答不上"你怎么知道它对"。

## 6.5 反向验证：怎么证明测试有效

全绿之后，做一次变异：

```typescript
// 原始
if (course.enrolledCount >= course.capacity) return { kind: 'reject', reason: 'full' };

// 变异：把 >= 改成 >
if (course.enrolledCount > course.capacity) return { kind: 'reject', reason: 'full' };
```

跑测试。**预期**：`正好剩 1 个` 那条应当红。

| 结果 | 说明 | 动作 |
|---|---|---|
| 红了 | 测试有效 | 改回去，记录到 `evidence.md` |
| 没红 | 这条测试从没验证过容量 | 补断言或补用例，重做变异 |

在 TS 里做变异有个便利：**类型不会拦住你**（`>=` 换成 `>` 类型完全合法），所以变异测试在 TS 项目里比在 Java 里更自然——编译器帮不了你，只有测试能。

---

## 6.6 覆盖率：看，但别追

```bash
pnpm vitest run --coverage
```

三条使用原则：

1. **看"哪些分支没被走过"**，而不是看百分比；
2. 业务代码低于 60% 说明漏测；**高于 95% 不代表质量好**（可能全是 `assertNotNull`）；
3. **不设覆盖率门槛**。设了之后，学生会写"调用一遍"的测试来刷数字。

---

## 6.7 CI：红不许合

```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm check
      - run: pnpm lint
      - run: pnpm test
```

**学生只需要做三件事**：push、看红绿、红了就修。不写 YAML，不管 runner。

> 国内网络不便时，用教师端轮询方案（见总方案 04）：学生 push 到 GitHub / Gitee 任一平台，教师端定时拉取跑同一套命令，看板出红绿。

---

## 6.8 AI 协作的三条纪律（与 Java 版完全一致）

1. **循环由你摇。** 代码可以让 AI 生成，但"运行 → 看结果 → 判断 → 再决定"这一圈必须你自己做。不要让它一口气改十个文件。
2. **测试先于实现。** 先让 AI 生成测试，你运行确认红，再让它生成实现。反过来就会得到"照着实现写测试"的自我确认循环。
3. **解释不了的不许合并。** 答辩时会随机点开一行问你"这行为什么这么写"。

**在 TS 里有一条额外的好处**：类型系统会当场告诉你 AI 生成的代码"哪里对不上"。**但类型对不等于逻辑对**——`as any` 一加，类型检查就失效了。所以在 review 时，看到 `any`、`as`、`!` 非空断言，要格外警惕。

---

## 6.9 练习

1. **搭环境**：从零建一个项目，跑通 `check` / `lint` / `test` 三条命令。记录你踩的坑（多半在 ESM 扩展名）。
2. **写第一条红**：为 `decideEnroll` 写一个"课程已满"的测试，先不实现函数，运行到红，截图。
3. **表驱动**：把 §6.3.1 的 5 条用例扩到 8 条，必须包含"容量 1 已选 0"和"容量 1 已选 1"两条相邻边界。
4. **HTTP 层**：用 `app.inject()` 写一个"未登录访问 /student/home 跳转登录页"的测试。
5. **变异**：把 `>=` 改成 `>`，跑测试，记录哪条红、哪条没红。**没红的那条就是你要补的。**

---

## 本章小结：带走三个判断

1. AC 写成可判定的句子，测试才能先红；写不红的 AC 都是伪判据。
2. 三层测试各测各的，HTTP 层只占一成——把断言都堆在HTTP层，失败时定位成本最高。
3. 变异测试『没红』比『全红』更值得警惕：它说测试根本没咬住实现。

> 这三条是**判断标准**，不是自检题答案——自检请自己过一遍，答案留给你自己验证。

---

## 6.10 自检

1. 为什么 `pnpm dev` 跑得好好的，CI 里 `pnpm check` 会报一堆类型错？
2. 三层测试里，为什么 HTTP 层只占 10%？如果一条 AC 只在纯函数层测过，风险是什么？
3. 变异测试"没红"意味着什么？为什么这比"全红"更有价值？

---

## 6.11 与 AI 协作

**让它做什么**：把一条 AC 转成表驱动测试；生成测试数据工厂；列出"这个功能的所有边界"——**列边界是它最擅长的事**，比你想得全。

**它会怎么骗你**：写出"看起来在测"的测试——`expect(result).toBeDefined()`、方法名 `test1`、一个测试里塞五个断言（失败时不知道哪个挂了）。它还会漏掉空集合与 0 值（第 11 章会专门收拾这两个）。

**你怎么验**：做一次变异（改坏实现），看测试会不会红；再逐条看断言是否"具体到值"，而不是"非空 / 非 undefined"。**断言越模糊，CI 越像装饰。**

---

*下一章：项目总览。六个迭代怎么切、架构怎么分层、每轮交什么。*
