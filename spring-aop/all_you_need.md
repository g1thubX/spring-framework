# spring-aop 模块 All You Need

## 技术特点
- **基于代理的 AOP 实现**：提供 `ProxyFactory`, `AdvisedSupport`, `MethodInterceptor` 等核心组件，支持 JDK 动态代理与 CGLIB。
- **Pointcut/Advisor 抽象**：实现 `AspectJExpressionPointcut`, `DefaultPointcutAdvisor`，便于用表达式和注解描述横切逻辑。
- **与 Spring 容器深度集成**：`BeanPostProcessor` 自动包装目标 Bean，配合 `@EnableAspectJAutoProxy` 实现声明式织入。

## 应用场景
- 实现日志、监控、审计、认证等横切关注点。
- 对接企业内部拦截器体系，提供可配置的调用链。
- 需要在不侵入业务代码的情况下扩展行为（重试、熔断、幂等）。

## 快速上手
1. 阅读 `src/main/java/org/springframework/aop` 下的核心接口，理解 Advice、Pointcut、Advisor 三要素。
2. 在示例模块中新建 `@Aspect` 或直接实现 Advice，使用 `ProxyFactory` 验证。
3. 通过 `./gradlew :spring-aop:test --tests '*ProxyFactoryTests'` 运行现有测试，确保改动不破坏兼容性。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle Wrapper、可选的 AspectJ 编译器（测试 load-time weaving 时使用）。
- IDE 需安装 Lombok/Annotation Processing（若阅读带注解的示例）。

### 构建与验证
- 基础编译：`./gradlew :spring-aop:compileJava`。
- 单元测试：`./gradlew :spring-aop:test --info`，关注 `build/reports/tests/test/index.html`。
- 发布本地 Maven：`./gradlew :spring-aop:publishToMavenLocal`。

### 示例运行
- 在 `spring-aop` 模块下创建 sandbox 测试：`ProxyFactory factory = new ProxyFactory(target); factory.addAdvice(new PerformanceMonitorInterceptor());`。
- 若需 AspectJ LTW，运行 `java -javaagent:org.aspectj.weaver.jar ...` 并在 classpath 中引用本模块。

### 调试技巧
- 使用 `-Dspring.aop.proxy-target-class=true/false` 快速切换代理模式。
- 打开 `org.springframework.aop` 日志到 DEBUG，观察 pointcut 匹配与代理创建过程。
- 在 `AdvisedSupport` 或 `DefaultAopProxyFactory` 处打断点，分析 advisor 链构建。

### 常见问题自检
- **循环依赖**：检查 Advisor/BeanPostProcessor 是否注入了待代理 Bean，本地可借助 `ApplicationContextRunner` 复现。
- **ClassCastException**：确认接口代理 vs. CGLIB 选择是否符合业务 Bean 定义。
- **AspectJ 表达式无效**：使用 `AspectJExpressionPointcutTests` 中的断言模板进行验证。
