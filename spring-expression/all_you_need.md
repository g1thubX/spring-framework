# spring-expression 模块 All You Need

## 技术特点
- **SpEL 表达式引擎**：支持属性访问、方法调用、集合操作、模板表达式和安全导航等语法。
- **类型转换与上下文集成**：结合 `EvaluationContext`, `TypeConverter`, `PropertyAccessor`，可访问 BeanFactory、Environment 数据。
- **性能优化**：提供表达式缓存、反射优化（ReflectivePropertyAccessor 候选）、解释/编译模式切换。

## 应用场景
- 在配置文件、注解（如 `@Value`、`@ConditionalOnExpression`）、安全规则、路由脚本中动态计算值。
- 构建 DSL 或规则引擎，复用 SpEL 的解析与执行能力。
- 扩展 Spring Data、Spring Security 等模块的表达式支持。

## 快速上手
1. 阅读 `org.springframework.expression` 包，掌握 `ExpressionParser`, `Expression`, `EvaluationContext` 三个核心角色。
2. 在单元测试中使用 `SpelExpressionParser` 执行表达式，熟悉语法。
3. 运行 `./gradlew :spring-expression:test --tests '*Spel*Tests'` 查看官方覆盖。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle、IDE（建议安装 SpEL 语法高亮插件）。
- 若要测试模板解析，准备 `StandardEvaluationContext` 和自定义 `PropertyAccessor`。

### 构建与验证
- 编译：`./gradlew :spring-expression:compileJava`。
- 测试：`./gradlew :spring-expression:test`。
- 发布：`./gradlew :spring-expression:publishToMavenLocal`。

### 示例运行
```java
ExpressionParser parser = new SpelExpressionParser();
Expression exp = parser.parseExpression("'Hello ' + #name");
StandardEvaluationContext ctx = new StandardEvaluationContext();
ctx.setVariable("name", "Spring");
String message = exp.getValue(ctx, String.class);
```

### 调试技巧
- 切换表达式模式：`parser.parseExpression(expr, new ParserContext(){...})` 或设置 `SpelParserConfiguration(SOFT_REFERENCES, true)`。
- 打开 `org.springframework.expression.spel` DEBUG 日志查看 AST。
- 在 `SpelExpression.getValue` 打断点，观察评估过程。

### 常见问题自检
- **安全问题**：限制表达式上下文可访问的类型，禁用 `T(java.lang.Runtime)` 等危险调用。
- **性能瓶颈**：开启编译模式 `SpelParserConfiguration(SpelCompilerMode.IMMEDIATE, this)`，并确认表达式重复使用。
- **属性解析失败**：自定义 `PropertyAccessor` 或在上下文注册目标 Bean。
