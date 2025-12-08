# spring-instrument 模块 All You Need

## 技术特点
- **类加载器检测与代理**：实现 `InstrumentationSavingAgent`、`InstrumentableClassLoader`，便于框架在运行时修改类定义。
- **Load-Time Weaving 支持**：提供 `LoadTimeWeaver`, `ClassFileTransformer` 集成，支撑 AOP、JPA、监控等场景的增量织入。
- **服务器/容器适配**：内置 Tomcat、WebLogic、JBoss 等容器的 `Instrumentation` 适配器。

## 应用场景
- 在 Spring 中启用 AspectJ LTW、JPA 类增强、运行时代理。
- 开发需要动态修改字节码的特性（如监控、调试器、探针）。
- 集成第三方 OSGi、应用服务器的自定义 classloader。

## 快速上手
1. 在目标应用 JVM 启动参数添加 `-javaagent:path/to/spring-instrument-*.jar`。
2. 在配置类上启用 `@EnableLoadTimeWeaving` 或声明 `LoadTimeWeaver` Bean。
3. 通过 `./gradlew :spring-instrument:test` 验证代理行为。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle、兼容的应用服务器或裸 JVM。
- 若需要调试代理字节码，安装 ASM/Bytecode Viewer。

### 构建与验证
- 编译：`./gradlew :spring-instrument:compileJava`。
- 测试：`./gradlew :spring-instrument:test`。
- 打包 agent：`./gradlew :spring-instrument:jar`，产物位于 `build/libs`。

### 运行与配置
- 启动命令示例：
  ```bash
  java -javaagent:libs/spring-instrument.jar -jar demo.jar
  ```
- 在 Spring Boot 中也可通过 `spring.jpa.properties.javax.persistence.provider` 等属性触发增强。

### 调试技巧
- 使用 `-Dspring.instrument.trace=true` 打印 transformer 注册日志。
- 若需要动态附加 agent，可借助 `com.sun.tools.attach.VirtualMachine`.
- 在 `ClassFileTransformer` 中设置断点观察字节码。

### 常见问题自检
- **Agent 版本不匹配**：确保 agent 与运行时 Spring 版本一致。
- **权限受限**：在受管容器内需要额外配置（如 Tomcat `setenv.sh`）。
- **性能影响**：仅注册必要的 transformer，避免对所有类执行复杂逻辑。
