# spring-beans 模块 All You Need

## 技术特点
- **核心 IoC 容器实现**：实现 `BeanFactory`, `BeanDefinition`, `InstantiationStrategy` 等，负责 Bean 的声明、生命周期、依赖注入与作用域管理。
- **强大的类型转换/属性绑定**：`BeanWrapper`, `TypeConverter`, `PropertyEditorRegistry` 支持嵌套属性、集合、数据校验。
- **可扩展的后处理链**：`BeanPostProcessor`, `BeanFactoryPostProcessor`, `SmartInitializingSingleton` 等钩子帮助开发者定制容器行为。

## 应用场景
- 构建任何基于 Spring 的应用都依赖该模块，无论是 Web、Batch 还是独立服务。
- 实现自定义注入语义、Bean 定义 DSL、配置元数据处理器。
- 在调试复杂容器问题时阅读/扩展 `spring-beans` 代码，理解底层。

## 快速上手
1. 从 `org.springframework.beans.factory.support` 包开始阅读，掌握 `DefaultListableBeanFactory` 的注册与实例化流程。
2. 通过 `BeanDefinitionBuilder` 在测试中动态注册 Bean，验证自定义特性。
3. 使用 `./gradlew :spring-beans:test --tests '*FactoryTests'` 跑回归套件，确保改动安全。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle Wrapper、IDE（建议 IntelliJ Ultimate）。
- 启用注解处理与 Lombok（若示例需要）。

### 构建与验证
- 编译：`./gradlew :spring-beans:compileJava`。
- 单测：`./gradlew :spring-beans:test`，并查看 `build/reports/tests/test/index.html`。
- 本地发布：`./gradlew :spring-beans:publishToMavenLocal`。

### 调试/演示
- 借助 `ApplicationContextRunner` 或 `AnnotationConfigApplicationContext` 搭建最小示例：
  ```java
  AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();
  ctx.register(AppConfig.class);
  ctx.refresh();
  ```
- 在 IDE 中对 `DefaultSingletonBeanRegistry`、`AbstractAutowireCapableBeanFactory` 打断点跟踪实例化流程。

### 常见问题自检
- **循环依赖/BeanCurrentlyInCreationException**：开启 `spring.beaninfo.ignore=true` 并检查是否可以通过 `@Lazy`、`ObjectFactory` 解决。
- **类型转换失败**：确认 `ConversionService` 或 `PropertyEditor` 是否注册。
- **性能问题**：使用 `BeanDefinitionOverrideException` 防止重复注册，或在大规模应用中启用 `context-indexer`。
