# spring-core 模块 All You Need

## 技术特点
- **基础工具箱**：提供 `Assert`, `StringUtils`, `CollectionUtils`, `ReflectionUtils`, `Resource`, `ResolvableType` 等工具类，是所有 Spring 模块依赖的核心库。
- **环境与属性管理**：包含 `Environment`, `PropertyResolver`, `PropertySources`，支持占位符解析与配置绑定。
- **可选组件支持**：`OptionalDependencyFactory`, `ClassUtils` 等帮助框架优雅地处理可选依赖、类加载策略。

## 应用场景
- 实现跨模块复用的工具方法，或为上层模块提供一致的基础设施。
- 在业务项目中直接使用 `StopWatch`, `PathMatcher`, `MimeTypeUtils` 等工具，减少对第三方库依赖。
- 需要深入了解 Spring 容器/数据/网络模块的共性行为时，查看该模块源码。

## 快速上手
1. 熟悉 `org.springframework.core`、`org.springframework.util` 包结构，了解常用工具 API。
2. 根据需求在自己的模块中直接引入（通常通过其它 Spring 依赖间接获得）。
3. 修改或贡献代码时运行 `./gradlew :spring-core:test --tests '*UtilsTests'`。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle、可选的 Kotlin（若需贡献 Kotlin 支持类）。
- IDE 中配置 JMH/Benchmark 插件（一些工具有性能测试）。

### 构建与验证
- 编译：`./gradlew :spring-core:compileJava`。
- 单测：`./gradlew :spring-core:test --info`，模块内测试数量多，建议 `--tests` 精准执行。
- JMH/基准（若需要）：`./gradlew :spring-core:jmh`（如在 build 中定义）。

### 示例运行
- 直接创建 `Resource resource = new ClassPathResource("application.properties");` 在测试中验证。
- 利用 `StandardEnvironment` 读取系统/环境变量，模拟配置解析。

### 调试技巧
- 打开 `-Dspring.equals.hash=true`（示例）等系统属性触发额外日志。
- 在 `DefaultParameterNameDiscoverer`, `PathMatchingResourcePatternResolver` 设置断点，分析反射与资源扫描逻辑。

### 常见问题自检
- **ClassUtils 找不到类**：检查模块层级及 classloader，必要时显式传入父加载器。
- **路径匹配异常**：确认 `PathMatcher` 实现（Ant vs. Regex），并考虑 `setCaseSensitive` 配置。
- **Resource 流未关闭**：使用 try-with-resources 或 `FileCopyUtils`，避免内存泄漏。
