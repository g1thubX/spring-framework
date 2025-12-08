# spring-jdbc 模块 All You Need

## 技术特点
- **模板化访问**：`JdbcTemplate`, `NamedParameterJdbcTemplate`, `SimpleJdbcInsert` 等封装了连接管理、异常转换与参数绑定。
- **声明式异常体系**：`SQLExceptionTranslator` 将厂商特定错误码转换成 Spring 的 `DataAccessException`。
- **结构化资源管理**：`DataSourceUtils`, `TransactionAwareDataSourceProxy` 让 JDBC 与 Spring 事务同步。

## 应用场景
- 在无需完整 ORM 的场景下快速构建数据访问层。
- 作为高性能、可控的 SQL 执行层，与 MyBatis、jOOQ、Querydsl 等结合。
- 编写数据迁移/批处理工具、健康检查探针。

## 快速上手
1. 在配置中定义 `DataSource` 与（可选）`PlatformTransactionManager`。
2. 注入 `JdbcTemplate`，编写查询/更新逻辑，使用 `RowMapper` 或 `BeanPropertyRowMapper` 映射结果。
3. 运行 `./gradlew :spring-jdbc:test --tests '*JdbcTemplateTests'` 了解边界情况。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、数据库驱动（PostgreSQL/MySQL/Oracle 等）、可本地或容器化数据库实例。
- 建议在开发阶段使用 Testcontainers 或 H2 复现增删改查。

### 构建与验证
- 编译：`./gradlew :spring-jdbc:compileJava`。
- 测试：`./gradlew :spring-jdbc:test`，可设置 `-Dspring.test.database.replace=NONE` 连接真实库。
- 发布：`./gradlew :spring-jdbc:publishToMavenLocal`。

### 示例运行
```java
@Autowired JdbcTemplate jdbcTemplate;
public List<User> findAll() {
    return jdbcTemplate.query("select id,name from users", (rs, i) -> new User(rs.getLong(1), rs.getString(2)));
}
```

### 调试技巧
- 开启 `logging.level.org.springframework.jdbc.core=DEBUG` 观察 SQL 与参数。
- 使用 `DataSourceUtils#releaseConnection` 确认连接正确归还。
- 对批量操作启用 `JdbcTemplate#setFetchSize`、`setMaxRows` 诊断性能。

### 常见问题自检
- **连接泄露**：确认所有访问走 `JdbcTemplate` 或已纳入事务管理；对于手工 `Connection`，务必在 finally 关闭。
- **SQL 方言差异**：通过 `DatabaseMetaData` 或自定义 `SQLExceptionTranslator` 处理厂商差异。
- **事务未生效**：检查 `@Transactional` 所在类是否被 Spring 管理，并确认 `DataSource` 被 TransactionManager 代理。
