# spring-orm 模块 All You Need

## 技术特点
- **主流 ORM 适配**：为 Hibernate, JPA, JDO, EclipseLink 等提供 `LocalContainerEntityManagerFactoryBean`, `HibernateTemplate`, `JpaTransactionManager` 等集成。
- **声明式资源管理**：协调 SessionFactory/EntityManager 与 Spring 事务、DataSource，同步 flush/clear。
- **异常转换**：借助 `PersistenceExceptionTranslator` 将供应商异常映射为 Spring `DataAccessException`。

## 应用场景
- 构建基于 JPA/Hibernate 的领域模型服务。
- 在已有 ORM 项目中引入 Spring 声明式事务、DAO 模板。
- 开发多租户、审计、懒加载增强等基础设施。

## 快速上手
1. 在配置中注册 `LocalContainerEntityManagerFactoryBean`、`JpaVendorAdapter`、`JpaTransactionManager`。
2. 使用 `@Transactional` 或 `JpaTemplate`/`HibernateTemplate` 访问实体。
3. 运行 `./gradlew :spring-orm:test --tests '*JpaTransactionManagerTests'` 确认行为。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、数据库驱动、本地数据库（H2/PostgreSQL/MySQL 等）。
- ORM 供应商依赖（Hibernate 6.x, EclipseLink 等）。

### 构建与验证
- 编译：`./gradlew :spring-orm:compileJava`。
- 测试：`./gradlew :spring-orm:test`，可通过 `-Dspring.test.database.replace=NONE` 切换真实数据库。
- 发布：`./gradlew :spring-orm:publishToMavenLocal`。

### 示例运行
```java
@Configuration
@EnableTransactionManagement
public class JpaConfig {
  @Bean LocalContainerEntityManagerFactoryBean emf(DataSource ds) { ... }
  @Bean PlatformTransactionManager txManager(EntityManagerFactory emf) {
     return new JpaTransactionManager(emf);
  }
}
```
- 在 Repository 中注入 `EntityManager` 或使用 Spring Data JPA。

### 调试技巧
- 打开 `org.springframework.orm.jpa` DEBUG 日志，查看 EntityManager 绑定。
- 使用 `HibernateJpaDialect` 自定义异常转换或 flush 策略。
- 在事务问题上结合 `TransactionSynchronizationManager` 日志定位。

### 常见问题自检
- **LazyInitializationException**：确保访问发生在事务范围内，或启用 OpenSessionInView。
- **多数据源**：为每个数据源配置独立的 `EntityManagerFactory` + `TransactionManager`。
- **DDL 差异**：通过 `hibernate.hbm2ddl.auto=validate` 或 Flyway/Liquibase 管理模式。
