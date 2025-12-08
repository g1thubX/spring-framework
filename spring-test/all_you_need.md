# spring-test 模块 All You Need

## 技术特点
- **测试上下文框架**：`SpringExtension`, `SpringJUnitConfig`, `@ContextConfiguration` 帮助测试用例重用 ApplicationContext，并提供缓存机制。
- **MockMvc/WebTestClient**：支持对 Servlet 与 WebFlux 控制器进行端到端测试，无需启动真实容器。
- **测试工具集**：`TestPropertyValues`, `ApplicationContextRunner`, `SocketUtils`, `MockRestServiceServer` 等覆盖 Web、Data、Messaging 场景。

## 应用场景
- 为 Spring 应用编写单元、集成、端到端测试。
- 自定义测试注解/扩展，封装常用配置。
- 模拟外部 HTTP/JDBC/消息依赖，构造稳定的自动化测试。

## 快速上手
1. 在 JUnit 5 中引入 `@ExtendWith(SpringExtension.class)` 或直接使用 `@SpringJUnitConfig`。
2. 配置测试用 ApplicationContext（JavaConfig/Xml），利用 `@ActiveProfiles`, `TestPropertySource` 调整环境。
3. 运行 `./gradlew :spring-test:test --tests '*MockMvcTests'` 学习示例。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle、JUnit 5、Mockito、AssertJ（模块已包含）。
- 可安装浏览器/REST 客户端用于辅助验证。

### 构建与验证
- 编译：`./gradlew :spring-test:compileJava`。
- 测试：`./gradlew :spring-test:test`（模块自身的验证）。
- 发布：`./gradlew :spring-test:publishToMavenLocal`。

### 示例运行
- Servlet 控制器：
```java
MockMvc mvc = MockMvcBuilders.standaloneSetup(new DemoController()).build();
mvc.perform(get("/demo")).andExpect(status().isOk());
```
- WebFlux：`WebTestClient.bindToController(new DemoHandler()).build()`。

### 调试技巧
- 设置 `spring.test.context.cache.maxSize` 观察上下文缓存行为。
- 对 MockMvc 请求开启 `andDo(print())` 或 `log().all()` 输出。
- 使用 `@DirtiesContext` 精准刷新应用上下文，避免状态污染。

### 常见问题自检
- **上下文缓存失效**：检查是否滥用 `@DirtiesContext` 或随机属性；尽量使用 `DynamicPropertySource`。
- **MockServer 未匹配**：确认请求 URL/方法完全一致，必要时增加 `expect()` 顺序。
- **Reactive 测试挂起**：确保 `StepVerifier` 中的背压与完成信号正确配置。
