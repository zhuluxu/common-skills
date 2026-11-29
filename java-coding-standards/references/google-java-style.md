# Google Java Style（P1 · 优先）

> 完整原文：https://google.github.io/styleguide/javaguide.html
> 本文件是**要点摘录 + 可执行表述**，规则歧义时以原文为准。

---

## 1. 源文件基础

| 规则 | 要求 |
|---|---|
| 文件名 | 与唯一的顶层 public 类同名，`.java` 后缀 |
| 编码 | **UTF-8** |
| 空白字符 | 除换行外只允许 ASCII 空格 `0x20`；**禁止 Tab 缩进** |
| 一行一个类 | 每个顶层类独立文件 |
| 特殊字符 | 有标准转义序列的用转义（`\n` 而非 `\012`） |

## 2. 文件结构

顺序固定，段间一个空行：

```
1. 版权/许可声明（若有）
2. package 声明
3. import
4. 唯一顶层类声明
```

- `package` 与 `import` **不换行**，且不受 100 列限制。
- `package-info.java` 无类声明；`module-info.java` 无 package 声明。

### import 规则

```java
// ✅ 正确
import static com.google.common.base.Preconditions.checkArgument;

import com.google.common.base.CharMatcher;
import java.util.List;

// ❌ 禁止：通配符
import java.util.*;
```

1. **禁止通配符 import**（静态或非静态）。
2. 静态 import 一组在前，非静态一组在后，**中间一个空行**；组内按 ASCII 排序。
3. **不换行**。
4. 静态嵌套类用普通 import，不用静态 import。

## 3. 格式

### 3.1 大括号（K&R 风格）

```java
// ✅
if (condition) {
  doSomething();
} else {
  doOther();
}

// ❌ 左括号换行（Allman 风格）
if (condition)
{
  doSomething();
}
```

- 左括号前不换行，左括号后换行，右括号前换行。
- 右括号后换行**仅当**它结束一条语句或方法/类体；后面跟 `else`、逗号时不换行。
- **空块**可写成 `{}`，但 `if/else`、`try/catch` 这类多块语句不允许。

### 3.2 缩进与行宽

| 项 | 值 |
|---|---|
| 块缩进 | **+2 空格** |
| 续行缩进 | **至少 +4 空格** |
| 行宽 | **100 字符**（按 Unicode 码点计） |

100 列例外：超长 URL、package/import、文本块内容、可复制的命令行、超长标识符。

### 3.3 换行位置

- 优先在**更高语法层级**断开。
- 非赋值运算符断行时，**符号在前**（`.`, `::`, `&`, `|` 同理）。
- 赋值运算符断行时，**符号在后**（两种都可接受）。
- 方法名/构造器名紧跟 `(`；逗号紧跟前面的 token。
- 不在 lambda 或 switch 的 `->` 附近断行（除非箭头后是单个无括号表达式）。

### 3.4 空白

需要的空格只有这些位置：

1. 关键字与 `(` 之间：`if (`, `for (`, `catch (`
2. 关键字与前置 `}` 之间：`} else`, `} catch`
3. 左大括号 `{` 之前
4. 二元/三元运算符两侧
5. `,` `;` `:` 之后，以及 cast 的 `)` 之后
6. `//` 之前与之后
7. 类型与标识符之间：`List<String> list`
8. 数组初始化器内两侧（可选）

不需要：`::` 与 `.` 两侧。

**水平对齐**（用空格把 token 排齐）：允许，但**从不要求**，也不要求维持既有对齐。

### 3.5 变量声明

```java
// ❌ 一行多变量
int a, b;

// ✅
int a;
int b;
```

- 局部变量**就近声明**，不要都堆在块开头。
- `for` 循环头里允许多变量。

### 3.6 数组

```java
String[] args;    // ✅ 中括号属于类型
String args[];    // ❌ C 风格
```

### 3.7 switch

- 每个 switch 必须**穷尽**所有可能值（语言不要求时也要有 `default`）。
- 旧式 `case:` 的 fall-through 必须写注释 `// fall through`。
- switch **表达式**必须是新式（`->`）。

```java
return switch (list.size()) {
  case 0 -> "";
  case 1 -> list.getFirst();
  default -> String.join(", ", list);
};
```

### 3.8 修饰符顺序

```java
public protected private abstract default static final sealed non-sealed
  transient volatile synchronized native strictfp
```

### 3.9 其他

- `long` 字面量用**大写 `L`**：`3000000000L`，不用 `l`。
- 文本块的开头 `"""` 独占一行，结尾 `"""` 与开头同缩进。
- 块注释 `/* ... */` 可与周围代码同缩进；多行时后续行以 `*` 对齐；不要用星号画框。
- `TODO` 格式：`// TODO: <链接> - <说明>`，避免写人名。

## 4. 命名

### 4.1 通用

- 只用 ASCII 字母数字，少数情况用下划线。
- **禁止前后缀**：`name_`、`mName`、`s_name`、`kName` 都不是 Google 风格。

### 4.2 按类型

| 类型 | 风格 | 示例 |
|---|---|---|
| 包 / 模块 | 全小写，单词直接拼接 | `com.example.deepspace` |
| 类 | `UpperCamelCase`，名词/名词短语 | `Character`、`ImmutableList` |
| 接口 | `UpperCamelCase`，名词或形容词 | `List`、`Readable` |
| 方法 | `lowerCamelCase`，动词/动词短语 | `sendMessage`、`stop` |
| 常量 | `UPPER_SNAKE_CASE` | `MAX_STOCK_COUNT` |
| 非恒定字段 | `lowerCamelCase` | `computedValues` |
| 参数 | `lowerCamelCase`，public 方法避免单字符 | `inputUserId` |
| 局部变量 | `lowerCamelCase`（final 也不算常量） | `localValue` |
| 类型变量 | 单大写字母 + 可选数字，或 `FooBarT` | `E`、`T2`、`RequestT` |

### 4.3 常量的判定标准

**static final 且内容深度不可变、方法无副作用**才算常量。

```java
// 常量
static final int NUMBER = 5;
static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");

// 不是常量（可变）
static final Set<String> mutableCollection = new HashSet<>();
static final Logger logger = Logger.getLogger(MyClass.getName());
static final String[] nonEmptyArray = {"these", "can", "change"};
```

### 4.4 camelCase 转换算法

1. 转纯 ASCII，去撇号（`Müller's` → `Muellers`）
2. 按空格和标点拆词（常见驼峰词再拆：`AdWords` → `ad words`）
3. **全部小写**，再按需大写首字母
4. 拼接

| 原文 | ✅ | ❌ |
|---|---|---|
| XML HTTP request | `XmlHttpRequest` | `XMLHTTPRequest` |
| new customer ID | `newCustomerId` | `newCustomerID` |
| supports IPv6 on iOS | `supportsIpv6OnIos` | `supportsIPv6OnIOS` |
| YouTube importer | `YouTubeImporter` | — |

## 5. 编程实践

| 规则 | 要求 |
|---|---|
| `@Override` | **只要合法就必须加**（含实现接口方法、重写 record 访问器）；父方法 `@Deprecated` 时可省 |
| 捕获异常 | **绝不空catch**。典型处理：记录日志，或包成 `AssertionError` 重抛。真要忽略时**必须写注释说明理由** |
| 静态成员 | 用类名限定：`Foo.aStaticMethod()`，不用实例引用 |
| `finalize` | **禁止重写** `Object.finalize`（已被标记移除） |

```java
// ✅ 忽略异常时说明理由
try {
  int i = Integer.parseInt(response);
  return handleNumericResponse(i);
} catch (NumberFormatException _) {
  // it's not numeric; that's fine, just continue
}
return handleTextResponse(response);
```

## 6. Javadoc

### 6.1 格式

两种都接受：

```java
/// Markdown 风格，正常换行
public int method(String p1) { ... }

/**
 * 传统风格，多行。
 */
public int method(String p1) { ... }

/** 短到能放一行时可用单行。 */
```

- 段落之间一个空行（传统风格里是只含对齐 `*` 的行）。
- 块标签顺序：`@param` → `@return` → `@throws`。
- 摘要片段（第一句）要能独立表达"做了什么"。

### 6.2 覆盖范围

- **每个 public 类、public/protected 成员**都要有。
- 例外：自解释的成员（如 `getFirstName()`）、`@Override` 方法。

### 6.3 示例

```java
/**
 * 按用户 ID 查询订单列表，按创建时间倒序。
 *
 * @param userId 用户 ID，不可为 null
 * @param page 页码，从 1 开始
 * @return 订单列表，无数据时返回空集合而非 null
 * @throws IllegalArgumentException userId 为空时抛出
 */
public List<OrderDTO> listOrders(Long userId, int page) { ... }
```

---

## 7. 自检清单

- [ ] 2 空格缩进，无 Tab
- [ ] 无超过 100 列的行（例外项除外）
- [ ] 无通配符 import
- [ ] 静态 import 在前，中间一个空行
- [ ] `if/else/for/do/while` 都带大括号
- [ ] 一个文件一个顶层类
- [ ] `@Override` 都加了
- [ ] 没有空 catch
- [ ] public 成员有 Javadoc
- [ ] 常量是 `UPPER_SNAKE_CASE`，且确实是不可变的
- [ ] 无 `name_` / `mName` 这类前后缀
