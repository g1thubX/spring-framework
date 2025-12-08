# spring-web 模块 All You Need

## 技术特点
- **Servlet API 支持**：`HttpMessageConverter`, `RestTemplate`, `ClientHttpRequest`, `ServletRequestUtils` 等构成 Servlet 栈的基础。
- **多协议的 HTTP 客户端**：提供 `RestTemplate`, `WebClient`（client 部分）和异步 `AsyncRestTemplate`（已废弃但仍兼容）。
- **跨模块公用基础设施**：`UriComponentsBuilder`, `RequestContextHolder`, `WebDataBinder` 等被 WebMvc/WebFlux/shared 组件复用。

## 应用场景
- 构建 REST 客户端、服务端通用组件。
- 扩展 HTTP 消息转换器、内容协商策略。
- 在非 Spring Boot 环境中仍希望拥有便捷的 Web 工具。

## 快速上手
1. 熟悉 `org.springframework.http` 与 `org.springframework.web` 包结构；了解 `HttpEntity`, `ResponseEntity`。
2. 在应用中直接注入 `RestTemplate` 或使用 `WebClient.create()` 调用外部服务。
3. 运行 `./gradlew :spring-web:test --tests '*RestTemplateTests'` 了解行为。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Servlet 容器（Tomcat/Jetty）或 HTTP Server（Netty）、Gradle。
- 若测试 `WebClient`, 推荐本地启动一个 mock HTTP server（WireMock）。

### 构建与验证
- 编译：`./gradlew :spring-web:compileJava`。
- 测试：`./gradlew :spring-web:test`。
- 发布：`./gradlew :spring-web:publishToMavenLocal`。

### 示例运行
```java
RestTemplate restTemplate = new RestTemplate();
ResponseEntity<String> response = restTemplate.getForEntity("https://httpbin.org/get", String.class);
```
- 自定义消息转换器：实现 `HttpMessageConverter<T>` 并注册到 `RestTemplate`。

### 调试技巧
- 开启 `logging.level.org.springframework.web.client=DEBUG` 捕获请求响应。
- 使用 `ClientHttpRequestInterceptor` 注入诊断信息。
- 对 URI 处理异常，在 `UriComponentsBuilder` 打断点查看变量。

### 常见问题自检
- **RestTemplate 超时**：显式设置 `RequestFactory`（如 `HttpComponentsClientHttpRequestFactory`）并配置连接/读取超时。
- **多部分上传失败**：确认 `FormHttpMessageConverter` 在 converters 中位置合适，且请求包含 `Content-Type: multipart/form-data`。
- **ThreadLocal 泄露**：使用 `RequestContextHolder.resetRequestAttributes()` 清理自定义线程。
