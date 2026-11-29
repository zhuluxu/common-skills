# 术语表（中英对照）

> 用途：统一 agent 与团队的用词，避免"同一个东西三种叫法"。
> 用法：删掉用不到的，补上项目特有的，存成项目根目录 `glossary.md`，在 `AGENTS.md` 里引用。

---

## 使用建议

1. **只保留项目真实用到的词**。100 条里通常只用 30 条，剩下的只会稀释注意力。
2. **补一列"本项目叫什么"**。比如 `DTO` 这列可能写"我们用 VO 表示返回对象"，这才是 agent 真正需要的。
3. **接口/DB 字段名以此为唯一来源**。术语表不只是给人看的，是给 agent 生成命名用的。

---

## 1. 语言与 JVM

| 中文 | English | 一句话 |
|---|---|---|
| 虚拟机 | JVM (Java Virtual Machine) | 执行字节码的运行时 |
| 即时编译 | JIT (Just-In-Time compilation) | 热点代码编译成本地机器码 |
| 字节码 | bytecode | `.class` 文件里的中间指令 |
| 垃圾回收 | GC (Garbage Collection) | 自动回收不可达对象 |
| 分代回收 | generational GC | 新生代/老年代分而治之 |
| 类加载器 | ClassLoader | 加载 class 到 JVM |
| 双亲委派 | parent delegation | 先交给父加载器，避免核心类被篡改 |
| 内存模型 | JMM (Java Memory Model) | 规定多线程读写的可见性与有序性 |
| 先行发生 | happens-before | JMM 的可见性保证规则 |
| 类型擦除 | type erasure | 泛型编译后擦除，运行时无泛型信息 |
| 反射 | reflection | 运行时获取/调用类成员 |
| 注解 | annotation | 元数据，框架据此做增强 |
| 自动装箱 | autoboxing | `int` ↔ `Integer` 自动转换 |
| 可变参数 | varargs | `String... args` |
| 函数式接口 | functional interface | 只有一个抽象方法的接口 |
| 流 | Stream | 声明式集合处理，惰性求值 |
| 记录类 | record | 不可变数据载体（Java 16+） |
| 密封类 | sealed class | 限定可继承者（Java 17+） |
| 模式匹配 | pattern matching | `instanceof` / `switch` 解构 |
| 文本块 | text block | `"""` 多行字符串 |
| 受检异常 | checked exception | 编译期强制处理 |
| 非受检异常 | unchecked exception | `RuntimeException` 及其子类 |
| 空指针异常 | NPE (NullPointerException) | 最常见的运行时异常 |

## 2. 并发

| 中文 | English | 一句话 |
|---|---|---|
| 线程池 | thread pool / ThreadPoolExecutor | 复用线程，控制并发度 |
| 核心线程数 | corePoolSize | 常驻线程数 |
| 阻塞队列 | BlockingQueue | 线程池的任务缓冲区 |
| 拒绝策略 | rejection policy | 队列满且线程满时的兜底 |
| 线程局部变量 | ThreadLocal | 每线程独立副本，用完必须 remove |
| 乐观锁 / 悲观锁 | optimistic / pessimistic lock | CAS vs 先加锁 |
| 自旋 | spin | 不挂起、循环重试 |
| 公平锁 | fair lock | 按等待顺序获取 |
| 可重入锁 | reentrant lock | 同线程可重复获取 |
| 同步器 | AQS (AbstractQueuedSynchronizer) | 锁与同步组件的基石 |
| 异步编排 | CompletableFuture | 组合多个异步任务 |
| 竞态条件 | race condition | 结果依赖执行时序 |
| 内存可见性 | visibility | 一个线程的写何时对另一线程可见 |

## 3. Spring 与框架

| 中文 | English | 一句话 |
|---|---|---|
| 控制反转 | IoC (Inversion of Control) | 对象创建交给容器 |
| 依赖注入 | DI (Dependency Injection) | 容器把依赖传进来 |
| 面向切面 | AOP (Aspect-Oriented Programming) | 横切逻辑集中处理 |
| 切面 / 切点 / 通知 | aspect / pointcut / advice | 在哪切、切哪里、切了做什么 |
| Bean 作用域 | bean scope | singleton / prototype / request |
| 自动装配 | auto-configuration | 按 classpath 推断配置 |
| 起步依赖 | starter | 一组依赖的打包约定 |
| 事务传播行为 | transaction propagation | `REQUIRED` / `REQUIRES_NEW` 等 |
| 隔离级别 | isolation level | 读未提交 / 读已提交 / 可重复读 / 串行化 |
| 事务回滚 | rollback | 默认只对 `RuntimeException` 生效 |
| 拦截器 / 过滤器 | interceptor / filter | Spring MVC 层 / Servlet 层 |
| 全局异常处理 | global exception handler | `@RestControllerAdvice` |
| 参数校验 | bean validation | `@Valid` + `@NotNull` 等 |

## 4. 工程与架构

| 中文 | English | 一句话 |
|---|---|---|
| 单一职责 | SRP (Single Responsibility) | 一个类只为一个变化原因负责 |
| 高内聚低耦合 | high cohesion, low coupling | 内部紧密、外部松散 |
| 领域驱动设计 | DDD (Domain-Driven Design) | 以领域模型驱动拆分 |
| 聚合根 | aggregate root | 一致性边界的入口对象 |
| 限界上下文 | bounded context | 领域边界与语言边界 |
| 贫血 / 充血模型 | anemic / rich domain model | 只有数据 vs 数据带行为 |
| 数据传输对象 | DTO (Data Transfer Object) | 跨层/跨进程传输 |
| 视图对象 | VO (View Object) | 面向前端展示 |
| 数据对象 | DO (Data Object) | 对应数据库表 |
| 业务对象 | BO (Business Object) | 业务逻辑内部使用 |
| 持久化对象 | PO (Persistent Object) | 与 DO 近似，视团队约定 |
| 数据访问对象 | DAO (Data Access Object) | 封装持久化操作 |
| Maven 坐标 | GAV (groupId/artifactId/version) | 唯一标识一个构件 |
| 依赖传递 | transitive dependency | 依赖的依赖自动引入 |
| 依赖范围 | dependency scope | compile / provided / test |
| 单元测试 | unit test | 隔离外部依赖 |
| 集成测试 | integration test | 连真实组件 |
| 测试覆盖率 | test coverage | 行/分支覆盖比例 |
| 桩 / 模拟 | stub / mock | 假实现 / 行为验证 |
| 断言 | assertion | 验证结果符合预期 |
| 持续集成 | CI (Continuous Integration) | 每次提交自动构建测试 |
| 技术债 | technical debt | 为短期交付欠下的重构成本 |
| 金丝雀发布 | canary release | 小流量先验证 |
| 蓝绿部署 | blue-green deployment | 两套环境切换 |

## 5. 数据与中间件

| 中文 | English | 一句话 |
|---|---|---|
| 事务特性 | ACID | 原子性/一致性/隔离性/持久性 |
| 索引 | index | 加速检索的数据结构 |
| 回表 | table lookup | 二级索引拿不到列，回主键树再查 |
| 覆盖索引 | covering index | 索引里就有全部所需列，免回表 |
| 最左前缀 | leftmost prefix | 联合索引按最左列生效 |
| 执行计划 | execution plan | `EXPLAIN` 看优化器怎么走 |
| 慢查询 | slow query | 超过阈值的 SQL |
| 分库分表 | sharding | 水平拆分 |
| 读写分离 | read-write splitting | 主写从读 |
| 缓存穿透 | cache penetration | 查不存在的数据，绕过缓存打库 |
| 缓存击穿 | cache breakdown | 热点 key 过期瞬间打库 |
| 缓存雪崩 | cache avalanche | 大量 key 同时失效 |
| 幂等 | idempotency | 重复执行结果一致 |
| 消息积压 | message backlog | 消费速度跟不上生产 |
| 注册中心 | registry | 服务发现 |
| 配置中心 | config center | 集中管理与热更新 |
| 网关 | gateway | 统一入口、鉴权、限流 |
| 熔断 | circuit breaker | 失败率超阈值快速失败 |
| 限流 | rate limiting | 控制单位时间请求量 |
| 降级 | fallback / degradation | 非核心功能让路 |
| 链路追踪 | distributed tracing | 跨服务调用链可视化 |
| 可观测性 | observability | metrics + logging + tracing |

## 6. 命名后缀（最容易被写错）

| 后缀 | 全称 | 用途 | 正确 | 错误 |
|---|---|---|---|---|
| DO | Data Object | 数据库表映射 | `UserDO` | `UserDo`、`UserDo` |
| DTO | Data Transfer Object | 跨层传输 | `UserDTO` | `UserDto` |
| VO | View Object | 前端展示 | `UserVO` | `UserVo` |
| BO | Business Object | 业务内部 | `UserBO` | `UserBo` |
| AO | Application Object | 应用层对象 | `UserAO` | `UserAo` |
| PO | Persistent Object | 持久化对象 | `UserPO` | `UserPo` |

**规则**：类名里缩写**全大写**（`XmlService`、`TcpUdpDeal`）；方法名里按驼峰（`getHttpMessage`）。

**布尔字段**：`deleted` ✅ / `isDeleted` ❌（RPC 反序列化会误判属性名）。

## 7. 分层方法前缀（阿里约定）

| 动作 | 前缀 | 示例 |
|---|---|---|
| 取单个 | `get` | `getOrderById` |
| 取多个 | `list` | `listOrdersByUser` |
| 取统计值 | `count` | `countPendingOrders` |
| 插入 | `save` / `insert` | `saveOrder` |
| 删除 | `remove` / `delete` | `removeOrder` |
| 修改 | `update` | `updateOrderStatus` |

不要用：`query`、`fetch`、`find`、`select` 混着来——同一个项目里只选一套。
