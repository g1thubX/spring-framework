# spring-context 模块 All You Need

## 技术特点
- **应用上下文实现**：`ApplicationContext`, `AnnotationConfigApplicationContext`, `GenericApplicationContext` 等封装 BeanFactory、环境、事件、消息源。
- **注解驱动编程模型**：`@Configuration`, `@ComponentScan`, `@Profile`, `@PropertySource` 等注解由本模块解析。
- **事件与资源体系**：`ApplicationEventPublisher`, `ResourcePatternResolver`, `MessageSource` 等帮助应用实现解耦通信与国际化。

## 应用场景
- 构建任何 Spring 注解驱动应用或自动配置框架。
- 实现 `@Enable` 风格的模块化开关、条件化装配与环境定制。
- 开发应用级事件监听、消息国际化或配置属性绑定功能。

## 快速上手
1. 了解 `ConfigurationClassPostProcessor` 如何处理 `@Configuration` 与 `@Bean`，阅读 `org.springframework.context.annotation` 包源码。
2. 使用 `AnnotationConfigApplicationContext` 编写最小示例并调试 Bean 生命周期。
3. 执行 `./gradlew :spring-context:test --tests '*AnnotationConfigTests'` 运行常用特性测试。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle Wrapper、可选的本地消息资源（Properties/UTF-8）。
- IDE 开启 Annotation Processing；若需要 GraalVM hints，可安装相应插件。

### 构建与验证
- 编译：`./gradlew :spring-context:compileJava`。
- 单测：`./gradlew :spring-context:test`，必要时添加 `-Dspring.context.test.profile=dev` 控制环境。
- 本地发布：`./gradlew :spring-context:publishToMavenLocal`。

### 运行/演示
- 创建 demo：
  ```java
  AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);
  ctx.getBean(MyService.class).run();
  ```
- 使用 `ContextLoaderListener` 集成到 Servlet 容器，或在测试中使用 `@SpringJUnitConfig`。

### 调试技巧
- 打开 `org.springframework.context.annotation` DEBUG 日志查看配置类处理细节。
- 在 `ConfigurationClassParser`、`ConditionEvaluator` 设置断点分析条件匹配。
- 使用 `Actuator /beans`（在示例应用中）验证 Bean 注册情况。

### 常见问题自检
- **@ComponentScan 范围错误**：确认基础包路径与模块化 classloader 配置；必要时指定 `basePackageClasses`。
- **Profile 未生效**：检查 `spring.profiles.active` 配置位置，并留意 `Environment` 合并顺序。
- **MessageSource 加载失败**：确保 `messages_xx.properties` 位于 classpath 根路径或在 `ReloadableResourceBundleMessageSource` 中正确配置前缀。
