# spring-context-indexer 模块 All You Need

## 技术特点
- **编译期组件索引**：使用 `javax.annotation.processing.Processor` 在编译阶段为 `@Component`, `@Configuration`, `@Bean` 等生成 `META-INF/spring.components` 索引。
- **减少启动扫描成本**：运行时可根据索引直接定位候选类型，避免全类路径扫描，提高大型应用启动速度。
- **增量友好**：APT 仅对新变更的源文件运行，适合与 Gradle 和 IDE 增量编译协作。

## 应用场景
- 大规模微服务或函数计算项目，需要优化 `@ComponentScan` 性能。
- 构建自定义 Starter/Enable 模块时，提前索引注解，提升自动配置效率。
- 结合 GraalVM AOT，提供更可预测的运行时元数据。

## 快速上手
1. 在消费项目中添加依赖：`annotationProcessor("org.springframework:spring-context-indexer")`。
2. 编译后检查 `META-INF/spring.components`，确认索引内容符合预期。
3. 在运行时启用 `spring.context.index.enabled=true`（默认 true），观察启动日志确认命中索引。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、支持 APT 的构建工具（Gradle/ Maven）、IDE（IntelliJ/Eclipse）。
- 若在多模块工程使用，确保各模块 `annotationProcessor` classpath 配置一致。

### 构建与验证
- 运行 `./gradlew :spring-context-indexer:compileJava` 编译处理器，`./gradlew :spring-context-indexer:test` 验证。
- 在示例项目执行 `./gradlew compileJava --info`，观察处理器输出。

### 运行/集成
- 生产环境无需额外部署，只需在应用构建时引入处理器。
- 若需调试，设置 `-Dspring.index.ignore=true`/`false` 对比性能差异。

### 调试技巧
- 在 IDE 中 attach 注解处理器调试：`javac -J-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:5005`。
- 使用 `spring-context-indexer` 的日志（`System.out`）或自定义 `Messager` 调整输出级别。

### 常见问题自检
- **索引未生成**：确认构建脚本中启用了 annotationProcessor 配置，且未被 KAPT/Delombok 覆盖。
- **重复条目**：在多模块聚合时确保 `META-INF/spring.components` 合并策略正确（如使用 `spring.factories` 风格资源合并插件）。
- **IDE 与构建结果不一致**：刷新 Gradle 项目或在 IDE 中显式启用 annotation processing。
