# spring-websocket 模块 All You Need

## 技术特点
- **WebSocket/STOMP 支持**：提供 `WebSocketHandler`, `SockJsService`, `StompBrokerRelayMessageHandler`，支持原生与 SockJS 回退。
- **与 Spring Messaging 集成**：`@EnableWebSocketMessageBroker`, `SimpMessagingTemplate`, `@MessageMapping` 构建注解驱动的实时应用。
- **可插拔的传输层**：支持 Servlet 容器、Undertow、Netty；同时提供 Handshake 拦截器、会话管理。

## 应用场景
- 构建聊天室、实时仪表盘、协同编辑、推送通知等实时产品。
- 将服务器事件推送至浏览器或移动客户端（SockJS/ STOMP）。
- 与消息代理（RabbitMQ, ActiveMQ, Artemis）配合实现分布式广播。

## 快速上手
1. 在配置类使用 `@EnableWebSocketMessageBroker`，设置 `setApplicationDestinationPrefixes` 与 `enableSimpleBroker` 或 `enableStompBrokerRelay`。
2. 编写 `@Controller` + `@MessageMapping` 处理方法，使用 `SimpMessagingTemplate` 发送消息。
3. 运行 `./gradlew :spring-websocket:test --tests '*StompBrokerRelayMessageHandlerTests'` 查看回归。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Servlet 容器或 Netty、消息代理（若使用 STOMP Relay）、前端调试工具（如 stomp-websocket 客户端）。
- 若启用 SockJS，需提供静态资源。

### 构建与验证
- 编译：`./gradlew :spring-websocket:compileJava`。
- 测试：`./gradlew :spring-websocket:test`。
- 发布：`./gradlew :spring-websocket:publishToMavenLocal`。

### 示例运行
```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
  public void registerStompEndpoints(StompEndpointRegistry registry) {
    registry.addEndpoint("/ws").setAllowedOrigins("*").withSockJS();
  }
  public void configureMessageBroker(MessageBrokerRegistry registry) {
    registry.enableSimpleBroker("/topic");
    registry.setApplicationDestinationPrefixes("/app");
  }
}
```

### 调试技巧
- 打开 `logging.level.org.springframework.web.socket=DEBUG` 以查看握手/订阅日志。
- 使用浏览器 DevTools 或 `wscat` 观察帧内容。
- 在 `SimpMessageSendingOperations` 上设置断点，排查消息路由。

### 常见问题自检
- **连接中断/握手失败**：确认跨域、TLS、代理配置，必要时添加 `HandshakeInterceptor`。
- **消息丢失**：检查 broker 是否开启持久化，客户端是否 ACK；对于 Simple Broker，考虑使用真实 STOMP broker。
- **SockJS 长轮询超时**：调整心跳、传输优先级，或检查代理对 WebSocket 的支持。
