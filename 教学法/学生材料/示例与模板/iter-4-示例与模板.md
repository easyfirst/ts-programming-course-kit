# 迭代 4 · 示例与模板

> 本轮纵切：**统计的边界**。核心不是"会算平均分"，是"分清 0 分和没录分"。

---

## 1. 纵切：AC-3「只有 1 人时的统计」

### 1.1 AC 原文

```markdown
### AC-3 单人课程的统计

- 级别：L3（边界）
- 命中风险：统计边界
- Given：课程 C1 只有 1 名学生，成绩 85
- When：教师查看 C1 的成绩统计
- Then：学生数 1、平均 85、最高 85、最低 85（不是 0，不报错）
- 对应测试：shouldComputeStats_whenOnlyOneStudent
```

### 1.2 测试

```java
@SpringBootTest
class GradeStatsAcceptanceTest {

    @Autowired GradeService grades;
    @Autowired CourseRepository courses;
    @Autowired GradeRepository gradeRepo;

    @Test
    void shouldComputeStats_whenOnlyOneStudent() {
        Long cid = seedCourseWithGrades(85);

        CourseStats s = grades.stats(cid);

        assertEquals(1, s.total());
        assertEquals(85.0, s.average(), 0.01);
        assertEquals(85, s.max());
        assertEquals(85, s.min());
    }

    @Test
    void shouldTreatZeroAsRealScore_notAsMissing() {
        Long cid = seedCourseWithGrades(0);

        CourseStats s = grades.stats(cid);

        assertEquals(1, s.total(), "0 分也是成绩，不能当没录");
        assertEquals(0.0, s.average(), 0.01);
    }

    @Test
    void shouldReturnEmptyStats_whenNoGrades() {
        Long cid = seedCourseWithGrades();   // 无成绩

        CourseStats s = grades.stats(cid);

        assertEquals(0, s.total());
        assertTrue(s.isEmpty() || s.average() == 0);
    }
}
```

### 1.3 实现

```java
public record CourseStats(int total, double average, int max, int min) {
    public boolean isEmpty() { return total == 0; }
}

@Transactional(readOnly = true)
public CourseStats stats(Long courseId) {
    // 只取"已录分"的分数；未录分是 null，不参与统计
    List<Integer> scores = gradeRepo.findScoresByCourse(courseId);

    if (scores.isEmpty()) {
        return new CourseStats(0, 0.0, 0, 0);      // 不要在这里抛异常
    }
    int max = scores.stream().mapToInt(Integer::intValue).max().orElse(0);
    int min = scores.stream().mapToInt(Integer::intValue).min().orElse(0);
    double avg = Math.round(
            scores.stream().mapToInt(Integer::intValue).average().orElse(0) * 10) / 10.0;
    return new CourseStats(scores.size(), avg, max, min);
}
```

Repository 查询（注意过滤条件，本轮要自己决定语义）：

```java
@Query("""
    select g.score from Grade g
    where g.enrollment.course.id = :cid
      and g.enrollment.active = true
      and g.score is not null
    """)
List<Integer> findScoresByCourse(@Param("cid") Long courseId);
```

### 1.4 三个必须自己回答的语义问题

写进 `decision.md`，不写就等着验收被问：

| 问题 | 两种合理答案 | 你要选一个 |
|---|---|---|
| `total` 是"选课人数"还是"已录分人数" | 选课人数更符合直觉，但会让"平均分"的分母对不上 | 建议：显示两个数，或明确写"已录分 N 人" |
| 退课学生的成绩算不算 | 不算（避免影响在读学生统计） | 建议：`active = true` 过滤，并在页面标注"不含退课" |
| 未录分的学生算不算 0 分 | 不算（0 分是真实成绩） | 必须不算，否则平均分被拉低 |

---

## 2. 好 / 不好对照

### 2.1 「0 分」与「未录入」

| 不好 | 后果 | 好 |
|---|---|---|
| 用 `0` 表示未录入 | 一个真考 0 分的学生永远显示"未录入"；平均分算错 | `Integer score` 用 `null` 表示未录；`0` 是合法值 |
| 用 `score > 0` 判断"有成绩" | 0 分被过滤掉 | `score != null` |
| 统计时不过滤 null | `NullPointerException` | 查询里 `is not null`，或 `filter(Objects::nonNull)` |

**这一条是本轮最值钱的判断。** 一个班几十人，真考 0 分的概率不低；用 0 当哨兵值，等于系统性地把一个学生抹掉。

### 2.2 平均分精度

| 不好 | 现象 | 好 |
|---|---|---|
| 直接 `average()` 输出 | `89.99999999999999` | 保留一位小数：`Math.round(x*10)/10.0` |
| 用 `double` 存分数 | 85.0000001 | 分数存 `Integer`，只在算平均时用浮点 |
| 四舍五入方式不统一 | 页面 90，导出 89.5 | 统一在 Service 里算完再往外传 |

### 2.3 AC 写法

| 不好 | 好 |
|---|---|
| 能看成绩统计 | Given C1 有 3 人 80/90/100，When 查看统计，Then 学生数 3、平均 90、最高 100、最低 80 |
| 成绩要在 0-100 之间 | Given 已选学生 S1，When 录 101，Then 保存失败且提示"分数须在 0-100"，库中无记录 |
| 边界要测 | Given 同一课程，When 录 0 分，Then 保存成功且统计平均 = 0（不是"暂无数据"） |

---

## 3. 模板

### 3.1 `docs/iter-4/decision.md`（实体方案）

```markdown
# 成绩实体设计决策

## 选择
A. 成绩作为 Enrollment 的字段（score / comment / gradedAt）
B. 独立 Grade 实体，@OneToOne 关联 Enrollment

我们选：______

## 理由（至少两条）
1.
2.

## 代价（至少一条）
1.

## 什么情况下会反悔
（例：如果以后要区分平时分/期末分，A 方案要加字段，B 方案加一行记录即可）
```

**两种都给满分。** 评分看的是"你有没有写出代价"，不是"选得对不对"。

### 3.2 `docs/iter-4/peer-review.md`（组间互审，周五 20 分钟）

```markdown
# AC 互审意见

- 审阅方：G__　被审方：G__
- 只挑"写着但不能判定"的条目，最多 3 条

| # | 对方原文 | 我的追问 | 建议改法 |
|---|---|---|---|
| 1 | "统计要准确" | 几个人？有 0 分吗？有未录分吗？ | 拆成三条具体场景 |
| 2 | | | |

- 被审方回应：采纳 __ 条，未采纳 __ 条（附理由）
```

### 3.3 `acceptance-record.md` 的本轮重点

```markdown
| # | 验收标准 | 判定 | 证据 |
|---|---|---|---|
| 5 | 单人统计 | ✅ | shouldComputeStats_whenOnlyOneStudent |
| 6 | 0 分是成绩 | ✅ | shouldTreatZeroAsRealScore_notAsMissing |
| 7 | 无人时显示暂无 | ✅ | shouldReturnEmptyStats_whenNoGrades |

- 教师追问：你们 `total` 是选课人数还是已录分人数？页面上用户看到的"平均分"分母是哪个？
```

---

## 4. 本轮专属提示

1. **`orElse(0)` 会掩盖 bug。** 空集合求平均用 `orElse` 是安全的（返回 0），但要同时用 `total == 0` 判断"暂无数据"，否则页面会显示"平均分 0"。
2. **`@Min/@Max` 只管实体保存，不管 Service 参数。** 从表单进来的值先校验一遍，再进 Service。
3. **统计接口尽量只读。** `@Transactional(readOnly = true)`，避免误写。
4. **别在模板里算统计。** Thymeleaf 里 `#aggregates.avg(...)` 看着方便，但逻辑跑到视图层，测试测不到。
5. **退课学生的成绩**：如果选了"保留但不展示"，要在页面上写清楚"已退课，成绩不计入统计"，否则学生会以为数据丢了。
