# spring-webflux 模块 All You Need

## 技术特点
- **全响应式 Web 框架**：基于 Reactor，提供 `RouterFunction`, `HandlerFunction`, `WebFluxConfigurer`, `WebClient` 等组件。
- **多运行时**：支持 Netty（默认）、Undertow、Servlet 3.1+ 容器，实现统一编程模型。
- **背压与函数式路由**：内建 backpressure 处理、`HandlerFilterFunction`、`FunctionalEndpoint` 等现代 API。

## 应用场景
- 构建高并发、IO 密集的 API 服务、流式数据接口、Server-Sent Events。
- 与 R2DBC、Reactive Redis、Kafka 等组合打造端到端响应式系统。
- 实现轻量边缘网关、GraphQL、实时推送等需要低开销的服务。

## 快速上手
1. 选择配置方式：`@Controller + @RestController`（注解）或 `RouterFunctions.route()`（函数式）。
2. 使用 `WebTestClient` 或 `curl` 验证端点；在需要外部调用时注入 `WebClient`。
3. 运行 `./gradlew :spring-webflux:test --tests '*WebHandlerTests'` 学习示例。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle、Netty/Undertow/Servlet 容器；可安装 Reactor Debug Agent 以提升诊断。
- 若使用 TLS，自行提供证书并在 `HttpServer` 上配置。

### 构建与验证
- 编译：`./gradlew :spring-webflux:compileJava`。
- 测试：`./gradlew :spring-webflux:test`，对性能敏感用例可加 `-Dreactor.schedulers.defaultBoundedElasticSize=...`。
- 发布：`./gradlew :spring-webflux:publishToMavenLocal`。

### 示例运行
```java
RouterFunction<ServerResponse> routes = RouterFunctions.route()
    .GET("/hello", req -> ServerResponse.ok().bodyValue("Hello"))
    .build();
HttpHandler handler = RouterFunctions.toHttpHandler(routes);
ReactorHttpHandlerAdapter adapter = new ReactorHttpHandlerAdapter(handler);
HttpServer.create().host("localhost").port(8080).handle(adapter).bindNow();
```

### 调试技巧
- 启用 `Hooks.onOperatorDebug()` 或 `ReactorDebugAgent` 获取堆栈。
- 在 `ServerWebExchange` 中检查请求上下文；使用 `log()` 操作符观察数据流。
- 对性能问题使用 `BlockHound` 检测阻塞操作。

### 常见问题自检
- **阻塞调用引发告警**：将阻塞逻辑放在 `Schedulers.boundedElastic()` 上或改用响应式 API。
- **响应超时**：调整 `WebClient`/`HttpClient` 超时，检查背压策略是否正确传播。
- **内存压力**：控制 `DataBuffer` 大小、及时释放引用，并监控 Netty 事件循环线程。
