# spring-jms 模块 All You Need

## 技术特点
- **模板化 API**：`JmsTemplate` 简化消息发送/接收，提供同步、异步、会话缓存等策略。
- **监听容器**：`DefaultMessageListenerContainer`, `SimpleMessageListenerContainer` 等具备自动重连、事务、并发控制。
- **与 Spring Messaging 互通**：支持将 JMS 消息转成 `Message<?>`，并通过 `@JmsListener` 注解驱动编程。

## 应用场景
- 构建依赖 ActiveMQ, Artemis, IBM MQ 等 JMS Broker 的企业集成系统。
- 实现事件驱动架构、异步任务调度、可靠命令传输。
- 在微服务间以 JMS 作为桥接层，与事务、监控体系集成。

## 快速上手
1. 在配置类中定义 `ConnectionFactory`（可使用 `CachingConnectionFactory`），并创建 `JmsTemplate`。
2. 对接监听器：启用 `@EnableJms`，在 Bean 上标注 `@JmsListener(destination="orders")`。
3. 执行 `./gradlew :spring-jms:test --tests '*JmsTemplateTests'` 验证行为。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、JMS Broker（本地容器或云服务）、Gradle。
- 若需 SSL/认证，在本地准备 keystore/truststore。

### 构建与验证
- 编译：`./gradlew :spring-jms:compileJava`。
- 测试：`./gradlew :spring-jms:test`，可通过 `-Dspring.jms.test.broker=artemis` 指定 broker。
- 发布：`./gradlew :spring-jms:publishToMavenLocal`。

### 运行/示例
```java
jmsTemplate.convertAndSend("order.queue", new OrderCreatedEvent(...));
```
- 监听：
```java
@JmsListener(destination = "order.queue")
public void handle(OrderCreatedEvent event) {}
```

### 调试技巧
- 打开 `logging.level.org.springframework.jms=DEBUG`，查看连接/会话生命周期。
- 使用 `JmsTemplate#setReceiveTimeout` 排查阻塞；配合 `ActiveMQConnectionFactory#setWatchTopicAdvisories(false)` 降噪。
- 如需追踪 ACK/事务，设置 `Session.CLIENT_ACKNOWLEDGE` 并监控 broker 控制台。

### 常见问题自检
- **消息重复**：检查事务与 `sessionTransacted` 设置，确保 ACK 模式正确。
- **连接中断**：配置 `DefaultMessageListenerContainer#setRecoveryInterval` 并观察 broker 日志。
- **序列化失败**：使用 `MappingJackson2MessageConverter` 或自定义 Converter 保持兼容。
