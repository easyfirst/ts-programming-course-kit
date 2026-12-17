# 迭代 1 · 认证

> 1 周 ｜ 课堂 4 学时 ｜ 课外 8–10 小时 ｜ 教材 §8
> **这是第一次完整走 ATDD。** 走通一遍，后面四轮都是同一个形状。

---

## 1 本轮一句话

**三种角色能注册、登录、退出，并且权限真的拦得住。**

---

## 2 你不需要做（范围外）

- ❌ 记住我、找回密码、邮箱验证
- ❌ 管理员后台
- ❌ 密码强度校验（只要求长度 ≥ 6）
- ❌ JWT / 前后端分离

---

## 3 已知风险

| 风险 | 表现 | 对策 |
|---|---|---|
| **权限越界**（首要） | 学生手敲 `/teacher/courses` 能进 | 必须有一条 AC 命中它 |
| 伪造登录 | 测试里直接塞 `session.user` | 测试必须走真实 POST /login 拿 cookie |
| 密码明文 | 库里能看到 `123456` | 字段命名 `password_hash`，代码里搜 `password ===` |
| 403/302 混用 | 未登录返回 403 | 未登录=302 跳登录；已登录无权限=403 |
| 登录后跳错页 | 总回 `/` | 按角色分流（`successHandler` 或登录后跳转逻辑） |

---

## 4 起手 AC（3 条）

```
AC-1 登录成功            [L2]
Given 已存在 student1（STUDENT，密码 123456）
When  POST /login { username:'student1', password:'123456' }
Then  302，Location=/student/home，且带 Set-Cookie

AC-2 密码错误            [L2]
Given 已存在 student1
When  POST /login，password='wrong'
Then  401，响应含"用户名或密码错误"，不下发 cookie

AC-3 权限越界            [L3] 命中风险：权限越界
Given 已用 student1 登录（拿到 cookie）
When  GET /teacher/courses
Then  403，响应体不含课程数据
```

**你必须自己补的三条**：注册重名、未登录跳转、密码非明文入库。

---

## 5 必交五件

| # | 产物 | 位置 |
|---|---|---|
| 1 | AC 6–8 条（老师签字） | `docs/iter-1/acceptance.md` |
| 2 | 测试 + **Red 证据** | `src/**/*.test.ts` + `docs/iter-1/evidence.md` |
| 3 | 实现 + PR | `src/auth/**` |
| 4 | 验收记录表 | `docs/iter-1/acceptance-record.md` |
| 5 | 复盘 + 周报 | `docs/iter-1/retro.md` |

---

## 6 自检（要能拿出证据）

- [ ] 每条 AC 都有对应测试方法，方法名能读出业务意图（`shouldReturn403_whenStudentAccessesTeacherPage`）
- [ ] `evidence.md` 里有 **Red 截图或编译失败日志**，且时间早于实现提交
- [ ] 权限 AC 是"真实登录后访问"，测试里没有 `session.user = ...`
- [ ] 密码 AC 断言了"不等于原文，且以 `$2` 开头"
- [ ] 做了一次变异：删掉守卫里的角色判断，确认权限那条会红
- [ ] CI 绿

---

## 7 三个常见坑

| 坑 | 现象 | 怎么办 |
|---|---|---|
| cookie 拼接错 | 登录成功但下个请求仍 401 | `[v].flat().join('; ')`，`set-cookie` 是数组 |
| session 不生效 | 同上 | `@fastify/cookie` 必须在 `@fastify/session` **之前**注册 |
| 用户名不存在与密码错误分开提示 | — | 两句话合并成一句，否则等于提供"用户名枚举"接口 |

---

## 8 验收会被问的三句

1. "把守卫里的 `u.role !== role` 删掉，哪条测试会红？"
2. "未登录访问为什么不返回 401？浏览器场景该怎样？"
3. "密码在库里长什么样？给我看一条。"

---

*下一轮：课程管理。这一轮你写的权限 AC，下一轮要以"回归判据"的身份再出现一次。*
