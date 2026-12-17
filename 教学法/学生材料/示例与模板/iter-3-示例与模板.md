# 迭代 3 · 示例与模板

> 本轮只给一条纵切：**并发不超卖**。它是全程最难的一条，看懂它，其他 AC 都是它的简化版。

---

## 1. 纵切：AC-3「并发不超卖」

### 1.1 先做决策：容量怎么算（写进 `design.md`）

```markdown
## 决策：已选人数怎么存

选择：A. Course 上存 enrolledCount，并用 @Version 乐观锁
理由：
  1. 列表页要显示"已选/容量"，每次 count 会 N+1 查询
  2. 用 @Version 能让并发冲突在数据库层被拦下，不依赖应用层判断
代价：
  - 选课与退课要维护两个地方（Course.enrolledCount 与 Enrollment 记录），可能不一致
  - 需要处理冲突异常，否则用户看到 500
什么情况下会反悔：如果以后要做"候补队列"，enrolledCount 的语义会变复杂，可能改用实时 count + 悲观锁
```

**两个方案的技术差异（必须知道）**：

| 方案 | 并发控制靠什么 | `@Version` 有用吗 |
|---|---|---|
| A. 存 `enrolledCount` | 更新 Course 时版本号冲突 | **有用**（本样例采用） |
| B. 实时 `count(enrollments)` | 需要 `@Lock(PESSIMISTIC_WRITE)` 或数据库唯一约束 + 重试 | **没用**（因为没更新 Course） |

选 B 却加了 `@Version`，会发现"锁根本没生效"——这是本轮最常见的误判。

### 1.2 测试（真并发，不是循环调用）

```java
@SpringBootTest
class OversellAcceptanceTest {   // 注意：类上不要加 @Transactional

    @Autowired EnrollmentService service;
    @Autowired EnrollmentRepository enrollments;
    @Autowired CourseRepository courses;
    @Autowired UserRepository users;

    @Test
    void shouldAllowOnlyOne_whenTenStudentsRaceForLastSeat() throws Exception {
        Course c = courses.save(new Course("并发测试课", 1));   // 容量 1
        List<Long> sids = createStudents(10);

        int n = 10;
        ExecutorService pool = Executors.newFixedThreadPool(n);
        CountDownLatch ready = new CountDownLatch(n);   // 都准备好了吗
        CountDownLatch go = new CountDownLatch(1);      // 一起冲

        List<Future<Boolean>> results = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            Long sid = sids.get(i);
            results.add(pool.submit(() -> {
                ready.countDown();
                go.await();
                try { service.enroll(c.getId(), sid); return true; }
                catch (Exception e) { return false; }
            }));
        }

        ready.await();
        go.countDown();                       // 同时起跑

        int ok = 0;
        for (Future<Boolean> f : results) if (f.get()) ok++;
        pool.shutdown();

        assertEquals(1, ok, "只能有 1 个成功");
        assertEquals(1, enrollments.countByCourseIdAndActiveTrue(c.getId()));
        assertEquals(1, courses.findById(c.getId()).orElseThrow().getEnrolledCount());
    }
}
```

**三个关键点，缺一个就不是并发测试**：

| 要点 | 为什么 |
|---|---|
| `CountDownLatch go` 同时放行 | 否则线程是排队执行的，压根不会冲突 |
| 测试类**不加** `@Transactional` | 加了之后所有线程共享一个事务，测不出并发 |
| 断言最终**数据库状态** | 只看返回值不够，可能两个都返回成功但只写了一条 |

### 1.3 实现

**① 实体加版本号**

```java
@Entity
public class Course {
    // ...
    private int capacity;
    private int enrolledCount;

    @Version
    private Long version;      // 这一行是本轮的核心
}
```

**② Service：先判断，再改字段**

```java
@Transactional
public void enroll(Long courseId, Long studentId) {
    Course c = courseRepo.findById(courseId)
            .orElseThrow(() -> new IllegalArgumentException("课程不存在"));

    if (c.getEnrolledCount() >= c.getCapacity()) {
        throw new CourseFullException("课程已满");
    }
    if (enrollmentRepo.existsByCourseIdAndStudentIdAndActiveTrue(courseId, studentId)) {
        throw new DuplicateEnrollmentException("已选过该课程");
    }

    c.setEnrolledCount(c.getEnrolledCount() + 1);   // 关键：改 Course → 触发版本检查
    enrollmentRepo.save(new Enrollment(c, studentRef(studentId), true));
}
```

**③ Controller：把冲突翻译成人话**

```java
try {
    enrollmentService.enroll(courseId, uid);
} catch (CourseFullException e) {
    model.addAttribute("error", "课程已满");
    return "course-list";
} catch (ObjectOptimisticLockingFailureException e) {
    model.addAttribute("error", "手速太快，有人抢先了，请重试");
    return "course-list";
}
```

`ObjectOptimisticLockingFailureException` 属于 `org.springframework.orm`，是 Spring 对 JPA 版本冲突的翻译。

### 1.4 验收要点

| 看什么 | 合格 |
|---|---|
| 测试是不是真并发 | 有 `CountDownLatch` 且测试类无 `@Transactional` |
| 锁是不是真生效 | 把 `@Version` 注释掉，并发测试应当变红（这是本轮变异验证之一） |
| 用户看到什么 | 不是 500 白页，是"请重试" |
| 名额有没有回退 | 失败的那 9 个，`enrolledCount` 不应当被加过又减（事务回滚应保证） |

---

## 2. 反向验证（本轮必做，首次）

### 2.1 怎么做

全绿之后，做三个变异，**逐个跑**，把结果填表：

| # | 变异 | 预期变红的测试 | 实际 | 结论 |
|---|---|---|---|---|
| 1 | `>=` 改成 `>` | shouldReject_whenCourseIsFull | | |
| 2 | 删掉 `@Version` | shouldAllowOnlyOne_whenTenStudentsRace | | |
| 3 | 去掉 `@Transactional` | 并发测试（可能出现部分写入） | | |

### 2.2 记录模板 `docs/iter-3/evidence.md`

```markdown
## 变异验证

### 变异 1：CapacityService L23 `>=` → `>`
- 命令：./gradlew test --tests "*OversellAcceptanceTest" --tests "*EnrollmentAcceptanceTest"
- 预期：课程已满那条红
- 实际：✅ 红了（CourseFull 断言失败）
- 恢复：已改回，重新全绿

### 变异 2：注释掉 Course.version 的 @Version
- 预期：并发测试红
- 实际：❌ **仍然绿**  ← 发现问题
- 分析：并发测试里 10 个线程读到的 count 都是 0，但……（写你的判断）
- 处理：加强断言 / 调整事务边界后重测，确认能红

### 变异 3：删 @Transactional
- 实际：并发测试红（有孤儿 Enrollment）
- 结论：事务边界确实必要
```

**"仍然绿"要如实写。** 它说明测试没覆盖到，比"全部通过"有价值得多——这正是本课程想让你看见的东西。

---

## 3. 好 / 不好对照

### 3.1 并发测试

| 不好 | 为什么不算并发 | 好 |
|---|---|---|
| `for (int i=0;i<10;i++) service.enroll(...)` | 串行执行，每次都能看到上一次的结果 | 线程池 + `CountDownLatch` 同时放行 |
| 类上加 `@Transactional` | 全在一个事务里，隔离掉了冲突 | 测试类不加事务，靠 Service 自己开 |
| 只断言"成功数 = 1" | 可能返回 1 但写了 2 条 | 同时断言 `enrolledCount` 与表记录数 |

### 3.2 异常处理

| 不好 | 问题 | 好 |
|---|---|---|
| `catch (Exception e) { return 500; }` | 把业务冲突和真 bug 混在一起 | 分别捕获 `CourseFullException` / `ObjectOptimisticLockingFailureException` |
| 冲突时静默重试 3 次 | 学生看不出发生了什么，也不知道为什么慢 | 先提示"请重试"，把自动重试作为挑战项 |
| 前端防抖当作方案 | 手敲接口就绕过 | 后端版本号/约束兜底，前端只做体验 |

### 3.3 AC 写法

| 不好 | 好 |
|---|---|
| 选课不能超卖 | Given 容量 1、0 人已选，When 10 线程同时选，Then 恰好 1 个成功、记录数 1、enrolledCount 1 |
| 退课要释放名额 | Given C1 容量 2、已选 2，When 学生 A 退课，Then 已选数变 1，且 B 能选上（再补一条验证） |

---

## 4. 模板

### 4.1 `docs/iter-3/design.md`

```markdown
# 迭代 3 设计决策

## 1. 已选人数怎么存
（用 §1.1 的表）

## 2. 时间冲突怎么判
- 存储格式：MON-1-2（星期-起节-止节）
- 冲突条件：同一天 且 区间重叠（startA <= endB && startB <= endA）
- 边界：同一门课重复选，算不算冲突？（本轮按"重复"单独处理，优先报重复）

## 3. 退课怎么处理
- 逻辑删除（active=false）还是物理删除：______
- 理由：______
- 退课后 enrolledCount 怎么变：______
```

### 4.2 `acceptance-record.md` 的本轮重点

验收时除了逐条判，额外问一句：

```markdown
- 并发判据：✅ 通过
- 证据：OversellAcceptanceTest 10 线程，通过数 1
- 教师追问：如果我把 @Version 删掉，你这条测试会红吗？
  → 学生回答：（现场答，不写稿）
```

**这一问是本轮验收的核心。** 答"会红"但说不出为什么，等于没做过变异验证。

---

## 5. 本轮专属提示

1. **`@Version` 只在"更新这个实体"时生效。** 如果你只往 Enrollment 插数据、不动 Course，锁是空的。
2. **冲突异常在事务提交时才抛。** 所以 `catch` 要放在**调用 Service 的那一层**（Controller 或非事务的外层方法），在 Service 内部 catch 是抓不到的。
3. **H2 支持并发，但默认隔离级别是 READ_COMMITTED。** 够用；不要去改隔离级别来"让测试过"。
4. **测试数据要能重复跑。** 用 `@BeforeEach` 清表或每次生成新课程，否则第二次跑就"课程已满"。
5. **别用 `synchronized`。** 它能让你这轮测试变绿，但那是单机假象，而且会把整个 Service 串行化。本轮要的是数据库层的乐观锁。
