# AGENTS.md 模板（Java 项目）

> 复制到项目**根目录**，把 `<...>` 换成实际内容，删掉用不到的行。
> 多模块项目可在子模块再放一份——agent 会读离目标文件最近的那个。
> 这份文件是 **P0**：优先级高于 Google 和阿里，但只覆盖它明确写到的点。

---

```markdown
# AGENTS.md

## 项目概览
- 用途：<一句话说明>
- 模块：<module-a / module-b / module-c>
- 技术栈：Java <17>、Spring Boot <3.2.x>、<MyBatis-Plus>、MySQL <8.0>、Redis <7>

## 构建与验证
- 编译：`mvn -q -T 1C compile`
- 单测：`mvn -q test -Dtest=<ClassName>`
- 全量检查：`mvn -q verify`
- 格式化：`mvn -q spotless:apply`
- 静态检查：`mvn -q checkstyle:check`
- 本地启动：`mvn spring-boot:run -Dspring-boot.run.profiles=local`

> 提交前必须 `mvn test` 全绿。改完代码主动跑一次编译，不要假设它能编过。

## 代码规范（必须）
<!-- 格式部分：Google Java Style -->
- 缩进 2 空格，行宽 100，禁止 Tab。
- 禁止通配符 import；静态 import 单独成组。
- 类 `UpperCamelCase`，方法/变量 `lowerCamelCase`，常量 `UPPER_SNAKE_CASE`。
- `if/else/for/do/while` 必须带大括号；`@Override` 合法就必须加。
- public 类与 public 方法必须有 Javadoc。

<!-- 工程部分：阿里巴巴手册 -->
- 依赖注入只用构造器，禁止 `@Autowired` 字段注入。
- 禁止吞异常；捕获后必须记录或转换，日志用占位符 `log.error("id={}", id, e)`。
- 资源使用 try-with-resources。
- 包装类比较用 `equals`；`BigDecimal` 用 `compareTo`。
- 布尔字段不加 `is` 前缀（`deleted` 而非 `isDeleted`）。
- 禁止拼音命名、禁止中英混拼。
- 线程池必须显式 `ThreadPoolExecutor`，禁止 `Executors.*`。
- `ThreadLocal` 用完必须 `remove()`。
- 禁止 `SELECT *`；SQL 用 `#{}` 预编译占位符。
- 表必备 `id` / `create_time` / `update_time`。

## 分层约定
- Controller：只做参数校验、调用 Service、组装响应；不写业务逻辑，不返回 Entity。
- Service：业务逻辑与事务边界；跨表写加 `@Transactional`，只读标 `readOnly = true`。
- DAO/Mapper：只做数据访问，不写业务判断。
- 对外接口统一返回 `Result<T>`；分页参数 `page` / `size`，默认 1 / 20。

## 测试要求
- 新增 Service 方法必须有单测；修 bug 先补复现用例。
- 单测不连真实 DB/中间件，用 Mockito + H2。
- 测试方法名 `should_<预期>_when_<条件>`；禁止只断言 `not null`。

## 提交与 PR
- 提交信息：`<type>(<scope>): <subject>`，type ∈ feat / fix / refactor / test / docs / chore。
- PR 描述包含：改动原因、影响范围、验证方式、回滚方案。

## 禁止事项
- 不要改与本任务无关的文件，不要顺手重排 import。
- 不要升级依赖版本，除非任务明确要求。
- 不要编造配置项或框架 API；不确定的写 `TODO(confirm): <待确认内容>`。
- 不要在日志里输出手机号、身份证、密码等敏感信息。

## 领域术语
<!-- 指向项目 glossary，避免同一概念多种叫法 -->
- 术语表见 `glossary.md`：订单 order / 明细 item / 快照 snapshot
- 对象后缀：DO（表映射）/ DTO（传输）/ VO（展示）/ BO（业务内部）
```

---

## 填写说明

| 段落 | 为什么重要 | 常见错误 |
|---|---|---|
| 构建与验证 | agent 会照着这些命令自测 | 写了不存在的命令，agent 会反复试错 |
| 代码规范 | 决定生成质量 | 只写"遵循规范"，没写具体值（2 还是 4 空格） |
| 分层约定 | 决定代码放哪 | 没写就默认往 Controller 里塞逻辑 |
| 禁止事项 | 减少返工 | 没写就会"顺手重构" |
| 领域术语 | 命名一致性 | 不写就每文件一套叫法 |

**长度控制**：一页以内。超过 150 行，agent 的注意力会被稀释，效果反而下降。细节放链接或 `references/`。
