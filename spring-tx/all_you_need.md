# spring-tx 模块 All You Need

## 技术特点
- **声明式事务管理**：`@Transactional`, `TransactionInterceptor`, `ProxyTransactionManagementConfiguration` 支持注解/ XML 驱动的 AOP 事务。
- **多种事务管理器**：`DataSourceTransactionManager`, `JpaTransactionManager`, `JtaTransactionManager`, `R2dbcTransactionManager` 等适配不同资源。
- **事务同步机制**：`TransactionSynchronizationManager` 协调线程绑定资源、监听器、回调。

## 应用场景
- 任何需要事务的一致性写操作：JDBC、JPA、JMS、R2DBC 等。
- 构建跨资源（JTA/XA、ChainedTransactionManager）的复杂事务方案。
- 实现自定义事务传播行为或监控。

## 快速上手
1. 在配置类启用 `@EnableTransactionManagement` 并声明合适的 `PlatformTransactionManager`。
2. 在服务层添加 `@Transactional` 指定传播、隔离、只读、超时。
3. 运行 `./gradlew :spring-tx:test --tests '*Transactional*Tests'` 验证。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、数据源/资源管理器、Gradle。
- 对应的驱动/库（JTA Provider、XA DataSource 等）。

### 构建与验证
- 编译：`./gradlew :spring-tx:compileJava`。
- 测试：`./gradlew :spring-tx:test`，可用 `-Dspring.test.database.replace=NONE` 指定真实 DB。
- 发布：`./gradlew :spring-tx:publishToMavenLocal`。

### 示例运行
```java
@Service
public class OrderService {
  @Transactional(isolation = Isolation.READ_COMMITTED, timeout = 5)
  public void placeOrder(Order order) { ... }
}
```
- 或使用 `TransactionTemplate` 编写程序式事务。

### 调试技巧
- 打开 `logging.level.org.springframework.transaction=TRACE` 观察传播、提交、回滚。
- 利用 `TransactionSynchronizationManager` 打印当前线程绑定资源。
- 自定义 `TransactionSynchronization` 记录事件。

### 常见问题自检
- **@Transactional 不生效**：确认类由 Spring 管理、方法为 `public` 且通过代理调用。
- **嵌套事务异常**：检查传播级别（`REQUIRES_NEW`、`NESTED`）与底层数据库能力。
- **长事务阻塞**：设置 `timeout`、`readOnly` 或拆分服务调用，必要时使用异步任务。
