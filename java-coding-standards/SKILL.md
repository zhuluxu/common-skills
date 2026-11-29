---
name: java-coding-standards
description: Java 编码规范与提示词 - 编写/审查/重构 Java 代码时按 Google Java Style 优先、阿里巴巴开发手册补充执行，含冲突裁决表、提示词模板与中英术语表 / Java coding standards - write, review, refactor Java with Google Java Style as primary and Alibaba manual as supplement; includes conflict resolution, prompt templates, glossary
---

# Java 编码规范 Skill

## 这个 skill 解决什么

让 agent 写 Java 时有确定的规则可依，而不是每次凭印象发挥。三件事：

1. **规则有优先级**：Google 优先，阿里补充，冲突有明确裁决（见下）。
2. **知识可分段取用**：速查表、冲突表、提示词、术语表各自独立，可以只读需要的那个文件。
3. **产出可校验**：给了格式化/checkstyle/p3c 的命令，规则不靠自觉。

**不适用**：Kotlin / Scala / Groovy；也不替代项目的架构决策（分层怎么切、微服务怎么拆）。

---

## 优先级：唯一裁决规则

| 级别 | 来源 | 说明 |
|---|---|---|
| **P0** | 项目根目录 `AGENTS.md`、团队在对话中的显式约定 | 最高。但只在明确写下的范围内覆盖，不做类推 |
| **P1** | **Google Java Style Guide** | 格式、命名、Javadoc 结构等硬规则的**默认答案** |
| **P2** | **阿里巴巴 Java 开发手册** | 补充 Google 未覆盖的工程实践：并发、集合、异常日志、MySQL、分层、安全 |
| **P3** | 当前文件及其邻近代码的既有风格 | 仅在 P1/P2 都沉默时生效 |

### 裁决四步

1. **同一事项 P1 与 P2 冲突** → 按 **P1（Google）**。典型：缩进 2 空格 vs 4 空格、行宽 100 vs 120。
2. **P2 更严格且与 P1 不矛盾** → **采纳 P2**。典型：布尔字段禁止 `is` 前缀、禁止拼音命名、线程池禁止用 `Executors` 创建。
3. **两者都沉默** → 跟随当前文件/模块现状，不主动"纠正"存量代码。
4. **P0 覆盖一切**，但只覆盖它写到的点。

> 为什么不干脆二选一：Google 管"格式和硬规则"，几乎不管工程实践；阿里管"怎么不写出生产事故"，但格式规则与 Google 冲突。合起来才是完整的一套。

完整对照见 [`references/00-precedence-and-conflicts.md`](references/00-precedence-and-conflicts.md)。

---

## 30 秒速查

高频硬规则。**G** = Google，**A** = 阿里，**G+A** = 两边一致。

| 规则 | 取值 | 来源 |
|---|---|---|
| 缩进 | **2 空格**，禁用 Tab | G（阿里 4 空格，让位） |
| 行宽 | **100** 字符 | G（阿里 120，让位） |
| 大括号 | K&R；`if/else/for/do/while` 必须带括号 | G+A |
| import | 禁止通配符；静态 import 单独成组，组间一个空行 | G |
| 类名 | `UpperCamelCase` | G+A |
| 方法/参数/变量 | `lowerCamelCase` | G+A |
| 常量 | `UPPER_SNAKE_CASE` | G+A |
| 包名 | 全小写、单数、点分 | A |
| 抽象类 | `Abstract` / `Base` 开头 | A |
| 异常类 | `Exception` 结尾 | A |
| 测试类 | 被测类名 + `Test` 结尾 | G+A |
| 数组声明 | `String[] args`（中括号跟类型） | G+A |
| 布尔字段 | **不加 `is` 前缀**（`deleted` 而非 `isDeleted`） | A |
| 命名语言 | 禁拼音、禁中英混拼 | A |
| `@Override` | 合法就必须加 | G |
| 捕获异常 | 禁止空 catch / 只 `printStackTrace` | G+A |
| 线程池 | 禁止 `Executors.*` 创建，必须显式 `ThreadPoolExecutor` | A |
| 包装类比较 | 必须 `equals`，禁止 `==` | A |
| `BigDecimal` | 比较用 `compareTo`，禁用 `equals` | A |
| 表设计 | 必备 `id` / `create_time` / `update_time` | A |
| `switch` | 必须穷尽 / 有 `default` | G+A |
| 单个方法 | ≤ 80 行（推荐） | A |

---

## 工作流

### A. 新写代码

1. 先确认技术栈与项目约定（有 `AGENTS.md` 就读它，P0 优先）。
2. 按速查表生成，**不要**引入项目里不存在的分层或抽象。
3. 生成后自查：命名、空指针、异常、事务边界、资源释放。
4. 跑校验命令（见下），把失败项修掉再交付。

### B. 改存量代码

- **局部一致 > 全局正确**：不给无关行重排格式、不调整无关 import。规范用于"新增的代码"，不是"顺手格式化整个文件"。
- 若存量与 P1 冲突（比如全项目 4 空格），**跟随现状**，除非用户明确要求统一。

### C. Code Review

用 [`references/prompts.md`](references/prompts.md) 里的 CR 模板。审查顺序建议：

```
正确性 → 并发/事务 → 安全 → 性能 → 可维护性 → 风格
```

风格问题放最后，且不与前三类混排——否则真正的 bug 会被格式噪音淹没。

### D. 生成格式配置 / 校验

见下节命令。**规则能机器校验就不要靠提示词。**

---

## 校验命令

```bash
# 格式化（Google 风格，2 空格 / 100 列）
mvn -q spotless:apply

# Checkstyle（Google checks）
mvn -q checkstyle:check

# 阿里 p3c 规则（PMD）
mvn -q pmd:check

# 只跑单模块
mvn -q -pl <module> spotless:apply
```

Maven 插件片段：

```xml
<!-- Google 风格格式化 -->
<plugin>
  <groupId>com.diffplug.spotless</groupId>
  <artifactId>spotless-maven-plugin</artifactId>
  <configuration>
    <java>
      <googleJavaFormat><version>1.22.0</version></googleJavaFormat>
      <removeUnusedImports/>
    </java>
  </configuration>
</plugin>

<!-- 阿里 p3c -->
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-pmd-plugin</artifactId>
  <configuration>
    <rulesets>
      <ruleset>rulesets/java/ali-comment.xml</ruleset>
      <ruleset>rulesets/java/ali-concurrent.xml</ruleset>
      <ruleset>rulesets/java/ali-naming.xml</ruleset>
      <ruleset>rulesets/java/ali-oop.xml</ruleset>
    </rulesets>
  </configuration>
  <dependencies>
    <dependency>
      <groupId>com.alibaba.p3c</groupId>
      <artifactId>p3c-pmd</artifactId>
      <version>2.1.1</version>
    </dependency>
  </dependencies>
</plugin>
```

> 版本号按项目实际调整；不确定时先 `mvn help:describe` 或查中央仓库，不要凭记忆写死版本。

---

## Agent 常见反模式

生成 Java 代码时最容易犯的 8 个错，见到直接改：

1. **用 4 空格缩进** —— 训练数据里阿里风格占多数，但本项目按 Google，**2 空格**。
2. **加通配符 import**（`import java.util.*`）—— 禁止，必须逐个列出。
3. **给布尔字段加 `is`** —— `isDeleted` 会让 RPC 反序列化把属性名认成 `deleted`。
4. **Controller 里写业务逻辑 / 返回 Entity** —— 只做参数校验与响应组装，返回 DTO。
5. **循环内查库** —— N+1 查询，改成批量查或 `IN` 一次捞。
6. **`catch` 后只 `printStackTrace()`** —— 等于吞异常，必须记录或转换后抛出。
7. **`Executors.newFixedThreadPool()`** —— 队列无界会 OOM，必须显式构造 `ThreadPoolExecutor`。
8. **单测只断言 `not null`** —— 没有验证行为，等于没测。

---

## 参考文件

按需读，不必全读。

| 文件 | 什么时候读 | 体量 |
|---|---|---|
| [`references/00-precedence-and-conflicts.md`](references/00-precedence-and-conflicts.md) | 不确定某条该按 Google 还是阿里时 | 中 |
| [`references/google-java-style.md`](references/google-java-style.md) | 需要格式/命名/Javadoc 的精确规则和例子 | 大 |
| [`references/alibaba-java-guidelines.md`](references/alibaba-java-guidelines.md) | 涉及并发、集合、异常日志、MySQL、分层、安全 | 大 |
| [`references/prompts.md`](references/prompts.md) | 要生成代码、做 CR、写单测、定位线上问题 | 中 |
| [`references/glossary.md`](references/glossary.md) | 命名拿不准、DO/DTO/VO 用错、需要中英对照 | 中 |
| [`assets/AGENTS.java.md`](assets/AGENTS.java.md) | 给新项目落一份 agent 配置 | 小 |

## 外部原文

- Google Java Style Guide：https://google.github.io/styleguide/javaguide.html
- 阿里巴巴 Java 开发手册（在线）：https://alibaba.github.io/p3c/
- 命名风格（16 条）：https://alibaba.github.io/p3c/编程规约/命名风格.html
- p3c 插件与规则集：https://github.com/alibaba/p3c

> 本 skill 是**要点摘录 + 裁决规则**，不替代原文。规则有歧义时以原文为准。
