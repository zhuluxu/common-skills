# 阿里巴巴 Java 开发手册（P2 · 补充）

> 完整原文：https://alibaba.github.io/p3c/
> **格式类规则（缩进、行宽、import）以 Google 为准**；本文件只保留 Google 未覆盖或更严格的条目。
> 标注：【强制】必须遵守｜【推荐】建议遵守｜【参考】视情况。

---

## 一、命名风格（Google 未覆盖的部分）

1. 【强制】命名**不得以下划线或美元符号**开头或结尾。
   反例：`_name`、`name_`、`$name`、`name$`
2. 【强制】**禁止拼音与英文混拼**，更不允许中文命名。
   正例：`alibaba`、`taobao`（国际通用音译可视同英文）
   反例：`DaZhePromotion`、`getPingfenByName()`、`int 某变量 = 3`
3. 【强制】类名 `UpperCamelCase`。例外：`DO` / `BO` / `DTO` / `VO` / `AO` / `PO` 等后缀全大写。
   正例：`MarcoPolo`、`UserDO`、`XmlService`、`TcpUdpDeal`
   反例：`UserDo`、`XMLService`、`TCPUDPDeal`
4. 【强制】方法名、参数名、成员变量、局部变量 `lowerCamelCase`。
   正例：`localValue`、`getHttpMessage()`、`inputUserId`
5. 【强制】常量全大写，下划线分隔，语义完整，不惜长。
   正例：`MAX_STOCK_COUNT`　反例：`MAX_COUNT`
6. 【强制】抽象类 `Abstract` 或 `Base` 开头；异常类 `Exception` 结尾；测试类以被测类名开头、`Test` 结尾。
7. 【强制】数组的中括号紧跟类型：`int[] arrayDemo`，不用 `String args[]`。
8. 【强制】**POJO 布尔类型字段禁止 `is` 前缀**，否则 RPC 反序列化会误判属性名。
   反例：`Boolean isDeleted` → 框架可能去找 `deleted`，取不到值抛异常。
9. 【强制】包名全小写，点分之间只有一个语义完整的单词，**统一单数**。
   正例：`com.alibaba.ai.util`、`MessageUtils`
10. 【强制】禁止不规范缩写。
    反例：`AbstractClass` → `AbsClass`、`condition` → `condi`
11. 【推荐】命名自解释，用完整单词组合。
    正例：`PullCodeFromRemoteRepository`　反例：`int a`
12. 【推荐】用了设计模式就在名字里体现：`OrderFactory`、`LoginProxy`、`ResourceObserver`。
13. 【推荐】接口方法和属性不加修饰符（`public` 也不加），加有效 Javadoc；接口里尽量不定义变量。
14. 【强制】Service / DAO 暴露的是接口，实现类用 `Impl` 后缀：`CacheServiceImpl implements CacheService`。
    【推荐】能力型接口用形容词（`-able`）：`Translatable`。
15. 【参考】枚举类名带 `Enum` 后缀，成员全大写：`ProcessStatusEnum.SUCCESS`。
16. 【参考】分层方法前缀：
    - 取单个：`get`
    - 取多个：`list`
    - 取统计值：`count`
    - 插入：`save` / `insert`
    - 删除：`remove` / `delete`
    - 修改：`update`
    - 领域模型：`xxxDO`（数据对象）、`xxxDTO`（传输对象）、`xxxVO`（展示对象）；`POJO` 是统称，禁止命名为 `xxxPOJO`

## 二、常量定义

- 【强制】不允许出现魔法值（未经定义的常量）直接出现在代码里。
- 【强制】`long` 字面量用大写 `L`，不用小写 `l`（易与数字 1 混淆）。
- 【推荐】常量按功能归类，不要都堆在一个类里；跨项目共享的常量放二方库。

## 三、OOP 规范

- 【强制】**包装类比较必须用 `equals`**，禁止 `==`（`Integer` 缓存只覆盖 -128~127）。
- 【强制】**`BigDecimal` 比较用 `compareTo`**，不用 `equals`（`1.0` 与 `1.00` 的 `equals` 为 false）。
- 【强制】`equals` 与 `hashCode` 必须成对重写。
- 【强制】POJO 类必须写 `toString`（排查问题用）。
- 【强制】禁止在 POJO 里同时存在 `isXxx()` 和 `getXxx()` 造成歧义。
- 【推荐】使用 `Objects.equals` / `Objects.hash` 简化实现。
- 【推荐】禁止在构造器里调用可被重写的方法。

## 四、集合处理

- 【强制】`Arrays.asList()` 返回的是固定长度列表，**不能 `add`/`remove`**。
- 【强制】`subList` 结果是视图，**不能强转为 `ArrayList`**，否则 `ClassCastException`。
- 【强制】集合转数组用 `toArray(new T[0])`，不用 `toArray()`（返回 `Object[]`）。
- 【强制】不要在 `foreach` 循环里对集合做 `remove`/`add`，用 `Iterator` 或 `removeIf`。
- 【推荐】`ArrayList` 预估容量并指定初始大小，避免扩容拷贝。
- 【推荐】`HashMap` 初始化时指定容量，避免多次 rehash。
- 【推荐】使用 `isEmpty()` 判空，不用 `size() == 0`。

```java
// ✅
Map<String, Integer> map = new HashMap<>(16);
list.removeIf(Objects::isNull);
```

## 五、并发处理

- 【强制】**禁止用 `Executors` 创建线程池**，必须显式 `new ThreadPoolExecutor(...)`，明确核心数、最大数、队列、拒绝策略。
  原因：`newFixedThreadPool` / `newCachedThreadPool` 的队列长度无界，可能 OOM。
- 【强制】`SimpleDateFormat` **线程不安全**，禁止作为静态共享变量；用 `DateTimeFormatter`（不可变、线程安全）。
- 【强制】`ThreadLocal` 用完必须 `remove()`，否则线程池复用会导致内存泄漏和脏数据。
- 【强制】禁止用 `stop()` 停止线程（已废弃），用中断或标志位。
- 【强制】加锁顺序要一致，避免死锁；能用无锁结构（`Atomic*`、`ConcurrentHashMap`）就不用锁。
- 【推荐】线程池命名要能定位来源：`new ThreadFactoryBuilder().setNameFormat("order-pool-%d")`。

```java
// ✅ 显式线程池
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    8, 16, 60L, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(200),
    new ThreadFactoryBuilder().setNameFormat("order-pool-%d").build(),
    new ThreadPoolExecutor.CallerRunsPolicy());
```

## 六、控制语句

- 【强制】禁止在 `finally` 块里使用 `return`（会吞掉 try 里的返回值/异常）。
- 【强制】禁止在条件表达式中做赋值操作（`if (a = b)`）。
- 【强制】`switch` 必须包含 `default`，且每个 `case` 要么 `break` 要么 `return`。
- 【推荐】嵌套深度不超过 3 层，超出用**卫语句**提前返回。
- 【推荐】方法行数不超过 80 行。
- 【推荐】参数个数不超过 3 个，超出封装成对象。
- 【推荐】避免使用 `!=` 做布尔判断的反向逻辑，用 `!` 或直接返回布尔表达式。

```java
// ✅ 卫语句
public void approve(Order order) {
  if (order == null) {
    return;
  }
  if (!order.isPending()) {
    return;
  }
  doApprove(order);
}
```

## 七、注释规约

- 【强制】类、类属性、public 方法**必须**有 Javadoc；用 `/** */`，不用 `//`。
- 【强制】所有抽象方法（含接口方法）必须 Javadoc，说明功能、参数、返回值、异常。
- 【强制】禁止提交注释掉的代码。
- 【推荐】`TODO` 必须写明人和时间：`// TODO: 张三 2026-12-01 待产品确认后删除`。
- 【推荐】注释说明"为什么"，而不是"是什么"（代码已经说明是什么）。

## 八、异常日志

### 异常处理

- 【强制】不要用异常做流程控制。
- 【强制】捕获异常必须处理：记录日志或转换后抛出，**禁止空 catch**。
- 【强制】`finally` 必须关闭资源；优先用 **try-with-resources**。
- 【强制】不要在 `finally` 里抛异常（会覆盖原异常）。
- 【推荐】自定义业务异常继承 `RuntimeException`，携带错误码。
- 【推荐】异常信息要包含**现场参数**，便于定位。

```java
// ✅
try (Connection conn = dataSource.getConnection()) {
  // ...
} catch (SQLException e) {
  log.error("查询订单失败, orderId={}", orderId, e);
  throw new OrderQueryException("ORDER_QUERY_FAILED", orderId, e);
}
```

### 日志

- 【强制】使用 SLF4J（`LoggerFactory.getLogger`），禁止直接用 Log4j/Logback 的 API。
- 【强制】使用**占位符**，禁止字符串拼接：`log.info("id={}", id)` 而非 `log.info("id=" + id)`。
- 【强制】禁止 `System.out.println` 输出到生产。
- 【强制】敏感信息（手机号、身份证、密码）禁止进日志。
- 【推荐】`trace`/`debug` 前先判断 `isDebugEnabled()`（复杂参数场景）。
- 【推荐】异常日志要带堆栈：`log.error("msg, id={}", id, e)`，异常对象放最后一个参数。

## 九、单元测试

- 【强制】单元测试必须遵守 **AIR** 原则：Automatic（自动）、Independent（独立）、Repeatable（可重复）。
- 【强制】不能有相互依赖的测试方法，不能依赖执行顺序。
- 【强制】测试粒度到方法级，一个方法一个用例组。
- 【推荐】核心业务、公共模块、核心框架的覆盖率 ≥ 70%。
- 【推荐】测试方法名用 `should_<预期>_when_<条件>`。
- 【推荐】不连真实 DB/中间件，用 H2 + Mockito。

## 十、MySQL 数据库

### 建表

- 【强制】表名、字段名**小写**，下划线分隔，禁止大写和驼峰。
- 【强制】必备三字段：`id`（主键）、`create_time`、`update_time`。
- 【强制】`VARCHAR` 长度按实际需要，禁止无脑 `VARCHAR(255)`。
- 【强制】金额用 `DECIMAL`，禁止 `FLOAT` / `DOUBLE`。
- 【推荐】表名用单数，加业务前缀（`order_info`、`user_account`）。
- 【推荐】字段尽量 `NOT NULL` 并给默认值。

### 索引

- 【强制】主键索引名 `PRIMARY`，唯一索引 `uk_<字段>`，普通索引 `idx_<字段>`。
- 【强制】区分度低的字段（如性别）不建索引。
- 【推荐】联合索引遵循**最左前缀**原则，把区分度高的列放前面。
- 【推荐】单表索引不超过 5 个。

### SQL

- 【强制】禁止 `SELECT *`，明确列出字段。
- 【强制】禁止在 `WHERE` 中对字段做函数运算或类型转换（索引失效）。
- 【强制】禁止大事务（一次操作大量数据），分批处理。
- 【强制】`UPDATE`/`DELETE` 必须带 `WHERE`，且先 `SELECT` 确认影响行数。
- 【推荐】分页深翻页用 `WHERE id > ?` 替代大 `OFFSET`。

## 十一、工程结构

- 【强制】分层职责：Controller 只做参数校验和响应组装；Service 承载业务逻辑；DAO/Mapper 只做数据访问。
- 【强制】禁止循环依赖。
- 【强制】二方库（公司内部库）依赖必须锁定版本，禁止 `SNAPSHOT` 上生产。
- 【推荐】按业务域分包，而非按技术层分包（大项目）。
- 【推荐】禁止在 Controller 里直接调用 DAO。

## 十二、安全规约

- 【强制】用户输入必须校验（长度、格式、范围），不能只靠前端。
- 【强制】禁止 SQL 拼接，必须用预编译（`#{}` 而非 `${}` in MyBatis）。
- 【强制】敏感数据禁止进日志、禁止明文落库。
- 【强制】涉及资源的操作必须做**越权校验**（不能只校验登录态）。
- 【强制】禁止在代码里硬编码密钥、密码、AppSecret。
- 【推荐】文件上传校验类型与大小，且不允许直接落到 Web 可访问目录。

---

## 自检清单（阿里部分）

- [ ] 无 `_` / `$` 开头结尾的命名
- [ ] 无拼音、无中英混拼
- [ ] 布尔字段无 `is` 前缀
- [ ] 包装类比较用 `equals`
- [ ] `BigDecimal` 用 `compareTo`
- [ ] `isEmpty()` 判空
- [ ] 无 `Executors` 创建线程池
- [ ] `ThreadLocal` 有 `remove()`
- [ ] 无空 catch，资源用 try-with-resources
- [ ] 日志用占位符，无字符串拼接
- [ ] 表有三字段，SQL 无 `SELECT *`
- [ ] 用户输入有校验，SQL 用预编译
