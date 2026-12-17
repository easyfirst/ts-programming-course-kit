# 迭代 1 · 示例与模板

> 本轮给一条**完整纵切**：一条权限 AC → 测试 → 实现 → 验收。
> 只给一条，不给整套代码。看懂这一条，剩下的照形状做。

---

## 1. 纵切样例：AC-3「权限越界」

### 1.1 AC 原文（写进 `acceptance.md`）

```markdown
### AC-3 学生不能访问教师页面

- 级别：L3
- 命中风险：权限越界
- Given：已存在 student1（角色 STUDENT，密码 123456），已成功登录
- When：请求 GET /teacher/courses
- Then：返回 403，页面不含任何课程数据
- 对应测试：shouldReturn403_whenStudentAccessesTeacherPage
```

### 1.2 测试（先写，先跑红）

```java
@SpringBootTest
@AutoConfigureMockMvc
class AuthorizationAcceptanceTest {

    @Autowired MockMvc mvc;

    @Test
    void shouldReturn403_whenStudentAccessesTeacherPage() throws Exception {
        // 真实走一遍登录，拿 session —— 不是 @WithMockUser 假装
        MvcResult login = mvc.perform(formLogin("/login").user("student1").password("123456"))
                             .andExpect(authenticated().withUsername("student1"))
                             .andReturn();
        MockHttpSession session = (MockHttpSession) login.getRequest().getSession(false);

        mvc.perform(get("/teacher/courses").session(session))
           .andExpect(status().isForbidden());
    }
}
```

需要的静态导入：

```java
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestBuilders.formLogin;
import static org.springframework.security.test.web.servlet.response.SecurityMockMvcResultMatchers.authenticated;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
```

**跑一次，必须红**（此时 `/teacher/courses` 还不存在 → 404，或未做权限 → 200）。
把这次运行的输出截下来放进 `evidence.md`。

> **为什么不用 `@WithMockUser`？**
> 它直接给你一个"已登录"的假身份，绕过了真实登录路径。用它测出来的 403，证明不了"登录后权限生效"，只证明了"注解生效"。本轮必须用真实登录。

### 1.3 实现（最小可过）

**① 角色来源**

```java
@Service
public class DbUserDetailsService implements UserDetailsService {

    private final UserRepository users;

    public DbUserDetailsService(UserRepository users) { this.users = users; }

    @Override
    public UserDetails loadUserByUsername(String username) {
        User u = users.findByUsername(username)
                      .orElseThrow(() -> new UsernameNotFoundException(username));
        return org.springframework.security.core.userdetails.User
                .withUsername(u.getUsername())
                .password(u.getPassword())
                .roles(u.getRole().name())      // STUDENT → ROLE_STUDENT
                .build();
    }
}
```

**② 权限规则**

```java
@Bean
SecurityFilterChain chain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(a -> a
            .requestMatchers("/login", "/register", "/css/**", "/h2-console/**").permitAll()
            .requestMatchers("/teacher/**").hasRole("TEACHER")
            .requestMatchers("/student/**").hasRole("STUDENT")
            .anyRequest().authenticated())
        .formLogin(f -> f.loginPage("/login").permitAll())
        .logout(l -> l.logoutSuccessUrl("/login?logout"));
    return http.build();
}
```

**③ 一个空的 Controller（只要存在，别 404）**

```java
@Controller
@RequestMapping("/teacher")
public class TeacherCourseController {
    @GetMapping("/courses")
    public String list() { return "teacher/course-list"; }
}
```

### 1.4 验收

| 步 | 做什么 | 证据 |
|---|---|---|
| 1 | 跑这条测试，变绿 | 测试输出截图 |
| 2 | 跑全部测试，确认其他没坏 | `./gradlew test` 全绿 |
| 3 | 手动验证一次（浏览器登录 student1 → 敲 /teacher/courses） | 截图（403 页面） |
| 4 | 填验收记录表 | 一行 |

**第 3 步不能省。** 测试绿了但浏览器行为不同，说明测试和真实链路有偏差——这本身就是值得记下来的发现。

---

## 2. 好 / 不好对照

### 2.1 测试命名

| 不好 | 好 |
|---|---|
| `testLogin1()` | `shouldRedirectToStudentHome_whenCredentialsValid()` |
| `test2()` | `shouldReturn403_whenStudentAccessesTeacherPage()` |

判据：**看方法名能背出这条 AC。**

### 2.2 断言

| 不好 | 问题 | 好 |
|---|---|---|
| `assertNotNull(result)` | 只要不崩就过，什么都没验 | `.andExpect(status().isForbidden())` |
| `assertTrue(page.contains("错误"))` | 太宽，"错误"出现在任何地方都算过 | `.andExpect(content().string(containsString("用户名或密码错误")))` |
| 只断言状态码 | 403 可能是因为 URL 不存在 | 同时断言状态码 + 页面不含数据 |

### 2.3 交叉复审记录

| 不好（等于没做） | 好 |
|---|---|
| "AI 审查通过，无问题 ✅" | 采纳 1 条 + 拒绝 1 条（附理由） |

好的样子：

```markdown
## 交叉复审记录（迭代 1）

- 生成：DeepSeek（SecurityConfig 初稿）
- 复审：Kimi（角色：安全审计）

### 采纳
1. 【高】`/h2-console/**` 在 permitAll 里，生产环境不该暴露
   → 改为仅在 dev profile 放开
2. 【中】`hasRole("TEACHER")` 与库里存 `TEACHER` 匹配，但未统一 `ROLE_` 前缀
   → 统一由 `roles()` 自动加前缀

### 拒绝
1. 【建议】引入 JWT 替代 Session
   理由：本轮目标是理解权限链路，JWT 会引入额外概念；且课程明确不做前后端分离主线。
2. 【建议】密码强度校验
   理由：超出本轮范围（指导书 §2 已排除），记入下轮候选。
```

---

## 3. 模板

### 3.1 `docs/iter-1/acceptance.md`

```markdown
# 迭代 1 验收标准

| # | 级别 | 命中风险 | 摘要 | 对应测试 |
|---|---|---|---|---|
| AC-1 | L3 | — | 登录成功跳学生首页 | shouldRedirectToStudentHome_whenCredentialsValid |
| AC-2 | L2 | — | 密码错误停留登录页 | shouldStayOnLogin_whenPasswordWrong |
| AC-3 | L3 | 权限越界 | 学生访问教师页 403 | shouldReturn403_whenStudentAccessesTeacherPage |

## AC-1 登录成功
- Given：
- When：
- Then：
```

> 表头四列（级别 / 风险 / 摘要 / 测试名）是本轮的最小要求。缺"测试名"那列，说明 AC 和测试已经脱节了。

### 3.2 `docs/iter-1/evidence.md`

```markdown
# 迭代 1 证据

## Red 证据（必须先于实现提交）
- 时间：2026-__-__ __:__
- 命令：./gradlew test --tests "*AuthorizationAcceptanceTest"
- 结果：编译失败（/teacher/courses 不存在）
- 截图：red-01.png

## Green 证据
- 时间：
- 结果：Tests: 6 passed
- 截图：green-01.png
```

### 3.3 `docs/iter-1/review.md`

直接用 §2.3 的结构（生成模型 / 复审模型与角色 / 采纳 / 拒绝）。

### 3.4 `docs/iter-1/retro.md`

```markdown
# 迭代 1 复盘

## 做得好（指向文件）
- `SecurityConfig.java` L18 用 hasRole 而不是手工判断字符串 —— 少写 5 行判断

## 做得不好（指向事件）
- AC-2 的断言写成 contains("错误")，被复审判为无效，返工 20 分钟

## 下次改什么（具体）
- 断言必须写完整文案；AC 定稿前先自问"这句能判定吗"
```

---

## 4. 本轮专属提示

1. **Security 6 不再有 `WebSecurityConfigurerAdapter`。** 网上大量教程是 Security 5 的写法，抄了会编译不过。认准 `SecurityFilterChain` + lambda。
2. **BCrypt 的占位符陷阱。** 示例里写 `$2a$10$...` 是占位符，直接粘进 `data.sql` 登录会失败。要么用 `new BCryptPasswordEncoder().encode("123456")` 现算一个，要么用示例给的完整值。
3. **CSRF。** 表单 POST 被 403 时，先看是不是缺 `_csrf` 隐藏域。第 0 轮禁用过 CSRF 的话，第 1 轮记得改回来。
4. **`hasRole` 会自动加 `ROLE_` 前缀。** 库里存 `TEACHER`，用 `hasRole("TEACHER")`；如果存的是 `ROLE_TEACHER`，要用 `hasAuthority("ROLE_TEACHER")`。
5. **登录成功但跳错页**：用 `defaultSuccessUrl("/home", true)` 或写一个按角色分流的 `AuthenticationSuccessHandler`。
