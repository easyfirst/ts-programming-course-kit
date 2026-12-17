# 迭代 2 · 示例与模板

> 本轮两条纵切：**分页边界**（判据怎么写细）与**归属校验**（校验写在哪一层）。
> 另外一个新东西：**影响面分析**——本轮真正的考点。

---

## 1. 纵切 A：AC-3「分页边界」

### 1.1 AC 原文

```markdown
### AC-3 第 2 页只有 1 条且不报错

- 级别：L3（边界）
- 命中风险：分页边界
- Given：库中已有 11 门课，每页 10 条
- When：请求 GET /courses?page=1&size=10
- Then：返回 200；列表只有 1 条；不抛异常
- 对应测试：shouldShowOneCourseOnSecondPage_whenElevenCourses
```

### 1.2 测试

```java
@SpringBootTest
@AutoConfigureMockMvc
class CoursePagingAcceptanceTest {

    @Autowired MockMvc mvc;

    @Test
    void shouldShowOneCourseOnSecondPage_whenElevenCourses() throws Exception {
        mvc.perform(get("/courses").param("page", "1").param("size", "10"))
           .andExpect(status().isOk())
           .andExpect(model().attribute("courses", hasSize(1)));
    }

    @Test
    void shouldReturnEmptyList_whenKeywordMatchesNothing() throws Exception {
        mvc.perform(get("/courses").param("keyword", "不存在的课"))
           .andExpect(status().isOk())
           .andExpect(model().attribute("courses", hasSize(0)));
    }
}
```

前提：测试用 `data.sql` 预置 11 门课（或用 `@Sql` 脚本）。**预置数据写死在测试里，不要依赖手工造的数据。**

### 1.3 实现

```java
// Repository
Page<Course> findByNameContaining(String keyword, Pageable pageable);

// Controller
@GetMapping("/courses")
public String list(@RequestParam(defaultValue = "0") int page,
                   @RequestParam(defaultValue = "10") int size,
                   @RequestParam(required = false) String keyword,
                   Model model) {
    Pageable p = PageRequest.of(page, size, Sort.by("id"));
    Page<Course> result = (keyword == null || keyword.isBlank())
            ? courseRepo.findAll(p)
            : courseRepo.findByNameContaining(keyword, p);

    model.addAttribute("courses", result.getContent());
    model.addAttribute("page", page);
    model.addAttribute("totalPages", result.getTotalPages());
    model.addAttribute("keyword", keyword == null ? "" : keyword);
    return "course-list";
}
```

模板里翻页链接**必须带 keyword**，否则翻页后搜索条件丢失：

```html
<a th:href="@{/courses(page=${page-1}, keyword=${keyword})}">上一页</a>
```

---

## 2. 纵切 B：AC-2「越权改课」

### 2.1 关键判断：校验写在哪一层

| 写法 | 能不能防住 | 说明 |
|---|---|---|
| 模板里 `th:if="${course.teacher.id == #authentication.name}"` 隐藏按钮 | ❌ 不能 | 手敲 URL 就绕过 |
| Controller 里 `if (course.getTeacher().getId() != userId) return 403` | ⚠️ 勉强 | 但每个入口都要写一遍，容易漏 |
| **Service 方法内校验** | ✅ 能 | 所有入口共用同一个判断，漏不掉 |

### 2.2 实现

```java
@Transactional
public void update(Long courseId, CourseForm form, Long currentUserId) {
    Course c = courseRepo.findById(courseId)
            .orElseThrow(() -> new IllegalArgumentException("课程不存在"));

    if (!c.getTeacher().getId().equals(currentUserId)) {
        throw new AccessDeniedException("只能修改自己的课程");
    }
    c.setName(form.getName());
    c.setCapacity(form.getCapacity());
    // ... 其余字段
}
```

Controller 只负责取当前用户、调 Service、把异常翻译成 403：

```java
@PostMapping("/teacher/courses/{id}")
public String update(@PathVariable Long id, @ModelAttribute CourseForm form,
                     @AuthenticationPrincipal UserDetails me) {
    Long uid = userRepo.findByUsername(me.getUsername()).orElseThrow().getId();
    courseService.update(id, form, uid);   // 校验在 Service
    return "redirect:/teacher/courses";
}
```

> **判据**：把 Controller 里所有 `if (权限)` 删掉，功能应当仍然安全。做不到，说明校验放错了层。

---

## 3. 影响面分析（本轮新增，1 页）

### 3.1 模板 `docs/iter-2/impact.md`

```markdown
# 迭代 2 影响面分析

## 我改了什么
| 文件 | 改了什么 | 为什么 |
|---|---|---|
| User.java | 加了 `@OneToMany List<Course> courses` | 教师要看自己的课 |
| SecurityConfig.java | 加了 `/teacher/**` 规则 | 教师页要保护 |

## 我判断可能影响
| 旧功能 | 为什么可能被影响 | 用什么证明没坏 |
|---|---|---|
| 登录 | User 实体变了，可能影响查询 | 跑第 1 轮 LoginAcceptanceTest |
| 注册 | 同上 | 跑第 1 轮注册测试 |
| 学生首页 | 若关联导致懒加载异常，首页可能 500 | 手动登录一次 + 跑首页测试 |

## 实际结果
- 判断对的：
- 判断错的：（写"我以为是 X，实际是 Y"，比"没影响"有价值）
- 没预料到的：
```

### 3.2 好 / 不好

| 不好 | 好 |
|---|---|
| "跑完全绿，应该没影响" | 先列 3 个可能受影响的旧功能，再逐个跑测试验证 |
| "只加了新包，不影响旧的" | "加了 `@OneToMany`，可能影响 User 的所有查询，跑登录+注册+首页三处" |

**要求**：先写判断，再跑测试。顺序反了，这份分析就没有训练价值——你只是在给已经发生的事编理由。

---

## 4. 好 / 不好对照（AC 层面）

| 不好 | 为什么 | 好 |
|---|---|---|
| 教师可以管理课程 | 管理谁？能不能管别人的？ | Given C1 属于 teacher1、已以 teacher2 登录，When 提交修改 C1 容量的请求，Then 403 且 C1 容量不变 |
| 课程列表有分页 | 每页几条？第 2 页怎样？ | Given 11 门课、每页 10 条，When 请求 page=1，Then 只有 1 条且 200 |
| 搜索能用 | 搜什么？搜不到呢？ | 上两条 + 搜索无结果返回空列表且不报错 |

---

## 5. 模板

### 5.1 `acceptance.md`（含回归判据）

```markdown
# 迭代 2 验收标准

| # | 级别 | 命中风险 | 摘要 | 对应测试 |
|---|---|---|---|---|
| AC-1 | L2 | — | 教师建课成功 | shouldCreateCourse_whenTeacherLoggedIn |
| AC-2 | L3 | 归属 | 改别人的课 403 | shouldReturn403_whenModifyingOthersCourse |
| AC-3 | L3 | 分页 | 第 2 页 1 条不报错 | shouldShowOneCourseOnSecondPage_whenElevenCourses |
| AC-4 | L2 | — | 搜索无结果返回空 | shouldReturnEmptyList_whenKeywordMatchesNothing |
| **AC-5** | **L3** | **回归** | **第 1 轮权限仍生效** | **shouldStillReturn403_whenStudentAccessesTeacherPage** |
```

> AC-5 就是"回归判据"。它跟第 1 轮的 AC-3 长得几乎一样——这不是抄，这是**故意重复**：旧判据要在新迭代里再跑一次。

### 5.2 `evidence.md`

```markdown
## Red 证据
- 命令：./gradlew test --tests "*CoursePagingAcceptanceTest"
- 结果：编译失败（Course 实体不存在）
- 截图：red-paging.png

## 回归证据（先于本轮开发）
- 时间：周一 09:20（开始改代码之前）
- 命令：./gradlew test
- 结果：第 1 轮 6 个测试全绿
- 截图：baseline-green.png
```

> "baseline-green" 这张截图很重要：它证明你**动手之前**系统是好的。没有它，后面出问题永远说不清是谁弄坏的。

---

## 6. 本轮专属提示

1. **上课时间字段本轮就定格式。** 建议存 `MON-1-2`（星期-起节-止节），第 3 轮做冲突检测时直接解析。存成"周一 1-2节"会在第 3 轮付出十倍代价。
2. **`Page` 不要直接丢给模板。** 传 `getContent()` + `getTotalPages()`，模板里少写逻辑。
3. **懒加载。** 模板里点 `course.teacher.name` 报 `LazyInitializationException`，用 DTO 或 `@EntityGraph(attributePaths = "teacher")`。
4. **一个 PR 一件事。** 「加 Course 实体」和「改 User」分成两个 PR，第 3 轮出问题时才能用 `git bisect` 定位。
