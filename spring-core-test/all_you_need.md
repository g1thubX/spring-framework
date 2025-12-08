# spring-core-test 模块 All You Need

## 技术特点
- **测试夹具与工具**：提供 `org.springframework.core.test.io`, `org.springframework.core.test.tools` 等包，封装临时文件、反射、类加载器、编译器等测试辅助能力。
- **编译器测试框架**：`CompilerTestUtils` 可在测试中动态编译 Java/Kotlin 代码，验证注解处理器或复杂反射逻辑。
- **一致性的断言/匹配器**：提供基于 AssertJ/JUnit 的扩展，减少重复代码。

## 应用场景
- 在 spring-* 模块单测中重用统一的编译、I/O、JSON、路径匹配辅助类。
- 构建自定义注解处理器、ASM 生成器时，借助它在测试中实时编译/装载代码。
- 作为示例了解如何搭建可维护的测试工具层。

## 快速上手
1. 浏览 `src/main/java/org/springframework/core/test` 包，熟悉各工具类职责。
2. 在其他模块的测试类中直接引入（Gradle `testImplementation(project(":spring-core-test"))` 已配置好）。
3. 运行 `./gradlew :spring-core-test:test` 确认自身工具稳定性。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle、必要的编译器（Javac/Kotlin）。
- 若需要调试 javac 进程，请确保本地开放调试端口。

### 构建与验证
- 编译：`./gradlew :spring-core-test:compileJava`。
- 测试：`./gradlew :spring-core-test:test --info`，确保工具自身行为受覆盖。
- 发布：`./gradlew :spring-core-test:publishToMavenLocal`（主要供内部模块依赖）。

### 示例运行
- 在任意模块单测中：
  ```java
  InMemoryCompiler compiler = InMemoryCompiler.compile("Demo", source);
  Class<?> type = compiler.loadClass("Demo");
  ```
- 使用 `TestSocketUtils` 申请可用端口，或 `ApplicationContextTester` 创建嵌套上下文。

### 调试技巧
- 对动态编译相关问题，启用 `-Dspring.compiler.verbose=true` 输出临时源码。
- 结合 `--tests '*CompilerTests'` 定位失败的编译用例。

### 常见问题自检
- **本地缺少工具链**：确认 `JAVA_HOME` 指向完整 JDK（含 javac）。
- **临时文件残留**：留意 `SimpleCache`/`TempFileUtils` 是否正确关闭，可在测试后强制清理 `build/tmp`。
- **与 IDE 测试差异**：在 IDE 中启用 "Delegate IDE build to Gradle"，避免 classpath 不一致。
