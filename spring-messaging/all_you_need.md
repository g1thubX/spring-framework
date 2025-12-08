# spring-messaging 模块 All You Need

## 技术特点
- **通用消息抽象**：定义 `Message`, `MessageChannel`, `MessageHandler`, `MessageConverter` 等，与底层协议无关。
- **注解驱动端点**：`@MessageMapping`, `@SendTo`, `@SubscribeMapping` 等用于 STOMP/WebSocket/RSocket。
- **集成支持**：为 `spring-websocket`, `spring-cloud-stream`, `spring-integration` 等提供基础契约。

## 应用场景
- 构建基于 STOMP/WebSocket/RSocket 的实时通信与推送系统。
- 开发与消息协议无关的业务层，后续可切换底层实现（JMS, AMQP 等）。
- 在应用内建立解耦的“应用总线”，通过 Channel/Handler 分发任务。

## 快速上手
1. 阅读 `org.springframework.messaging` 包中的核心接口，理解消息流转模型。
2. 在 WebSocket 应用中声明 `@Controller` + `@MessageMapping`，由 `SimpAnnotationMethodMessageHandler` 处理。
3. 运行 `./gradlew :spring-messaging:test --tests '*AnnotationMethodMessageHandlerTests'` 验证。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle、可选的消息代理（RabbitMQ, ActiveMQ, Redis, Kafka 等）。
- 若使用 STOMP over WebSocket，准备浏览器或脚本客户端。

### 构建与验证
- 编译：`./gradlew :spring-messaging:compileJava`。
- 测试：`./gradlew :spring-messaging:test`，必要时开启 `-PstompBroker=true` 的集成测试。
- 发布：`./gradlew :spring-messaging:publishToMavenLocal`。

### 示例运行
```java
@Controller
public class ChatController {
  @MessageMapping("/chat.send")
  @SendTo("/topic/public")
  public ChatMessage send(ChatMessage message) {
     return message;
  }
}
```
- 配置 `MessageConverter` 处理 JSON 与文本互转。

### 调试技巧
- 启用 `logging.level.org.springframework.messaging=DEBUG` 查看消息路由。
- 对 `SimpUserRegistry`, `SubProtocolWebSocketHandler` 设置断点，分析订阅/发送。
- 在测试中使用 `TestChannelBinder` 或 `ExecutorSubscribableChannel` 模拟 Channel。

### 常见问题自检
- **消息找不到通道**：确认 `@EnableWebSocketMessageBroker` 或自定义 `MessageBrokerRegistry` 的目的地前缀。
- **序列化失败**：替换 `MappingJackson2MessageConverter` 的 ObjectMapper，保证类型信息。
- **背压控制**：对于高速通道，可配置 `TaskExecutor` 与队列容量，或采用 Reactor Flux 桥接。
