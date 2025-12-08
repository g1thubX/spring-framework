# spring-r2dbc 模块 All You Need

## 技术特点
- **响应式关系数据库访问**：基于 R2DBC SPI，提供 `DatabaseClient`, `R2dbcEntityTemplate`, `ConnectionFactoryUtils` 等 API。
- **整合 Reactor**：所有 API 返回 `Mono`/`Flux`，支持 backpressure、调度器切换、上下文传播。
- **轻量映射层**：`MappingR2dbcConverter`, `RelationalEntityTemplate` 提供与 Spring Data R2DBC 一致的映射体验。

## 应用场景
- 构建高并发、IO 密集型应用，使用 Postgres, MySQL, MSSQL 等 R2DBC 驱动。
- 在 WebFlux 服务中以非阻塞方式访问数据库。
- 构造数据迁移、流式查询、事件溯源等场景。

## 快速上手
1. 准备 R2DBC 驱动（如 `io.r2dbc:r2dbc-postgresql`）和 `ConnectionFactory`。
2. 创建 `DatabaseClient databaseClient = DatabaseClient.create(connectionFactory);` 或使用 `R2dbcEntityTemplate`。
3. 运行 `./gradlew :spring-r2dbc:test --tests '*DatabaseClientIntegrationTests'` 了解 API。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle、支持 R2DBC 的数据库；可用 Testcontainers 快速启动。
- Reactor Debug Agent（可选）以获得更佳堆栈。

### 构建与验证
- 编译：`./gradlew :spring-r2dbc:compileJava`。
- 测试：`./gradlew :spring-r2dbc:test`，通过 `-Pdb=postgres` 选择实际驱动。
- 发布：`./gradlew :spring-r2dbc:publishToMavenLocal`。

### 示例运行
```java
databaseClient.sql("SELECT * FROM users WHERE id = :id")
    .bind("id", 1)
    .map(row -> row.get("name", String.class))
    .first();
```
- 与 WebFlux Controller 结合返回 `Mono<ResponseEntity<?>>`。

### 调试技巧
- 启用 `Hooks.onOperatorDebug()` 或 `ReactorDebugAgent` 获得堆栈。
- 打开 `logging.level.org.springframework.r2dbc=DEBUG` 查看 SQL 与绑定参数。
- 使用 `ConnectionFactoryOptions` 日志排查连接字符串。

### 常见问题自检
- **阻塞调用**：确保不在 Reactor 线程中调用 JDBC/阻塞 API，可借助 BlockHound。
- **事务处理**：使用 `ConnectionFactoryUtils#currentConnection` 或 `R2dbcTransactionManager`，并在 WebFlux 中启用 `@Transactional`。
- **驱动功能差异**：检查驱动对批处理、自增主键的支持，必要时使用自定义 SQL。
