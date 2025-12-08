# spring-aspects 模块 All You Need

## 技术特点
- **预制 AspectJ 切面**：提供事务、缓存、配置、JMX 等注解的 AspectJ 实现，例如 `AnnotationTransactionAspect`, `AnnotationCacheAspect`。
- **领域注入支持**：`AnnotationBeanConfigurerAspect`, `ConfigurableObject` 等让非 Spring 管理的对象也能注入依赖。
- **Schema 与注解并存**：同一功能可通过 XML schema、注解或 AspectJ weaving 启用，降低迁移成本。

## 应用场景
- 需要在使用 AspectJ 编译/织入时重用 Spring 的声明式事务、缓存、监控逻辑。
- Domain Model 由外部创建（如 JPA `new` 实体），但仍希望注入 Spring Bean。
- 在极端性能或安全场景下通过编译期织入减少运行期开销。

## 快速上手
1. 确认主工程已启用 AspectJ（AJC 编译或 LTW），再在 `META-INF/aop.xml` 中导入所需切面类。
2. 根据需求挑选具体切面，例如事务：`org.springframework.transaction.aspectj.AnnotationTransactionAspect`。
3. 使用 `./gradlew :spring-aspects:test --tests '*AspectTests'` 验证配置效果。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、AspectJ 1.9+（编译器与 weaver）、Gradle。
- 若使用 LTW，准备 `-javaagent:aspectjweaver.jar`。

### 构建与验证
- 编译：`./gradlew :spring-aspects:compileJava`。
- 单测：`./gradlew :spring-aspects:test`，重点关注 `build/reports/tests/test`。
- 将产物发布到本地仓库：`./gradlew :spring-aspects:publishToMavenLocal`。

### 运行/织入流程
1. 在业务项目依赖 `spring-aspects`。
2. 配置 `aop.xml` 或 `@EnableLoadTimeWeaving`，确保 weaver 能找到切面。
3. 启动应用：`java -javaagent:aspectjweaver.jar -jar demo.jar`。

### 调试技巧
- 设置系统属性 `org.aspectj.weaver.Dump.CLEAN` 以输出织入后的 class，分析是否生效。
- 使用 `-Dspring.aspectj.autoproxy.proxyTargetClass=true` 控制底层代理策略。
- 打开 `org.springframework.transaction.aspectj` DEBUG 日志跟踪事务边界。

### 常见问题自检
- **切面未生效**：确认 `aop.xml` 位于 `META-INF`，且 weaver/runtime classpath 包含本模块。
- **性能下降**：针对任意切点使用 `within`/`annotation` 精准匹配，避免过宽表达式。
- **Gradle 编译错误**：若依赖 AspectJ 编译器，在 `build.gradle` 中配置 `ajc` 并同步本模块版本。
