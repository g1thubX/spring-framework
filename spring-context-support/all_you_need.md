# spring-context-support 模块 All You Need

## 技术特点
- **第三方集成适配层**：提供对 JavaMail、Quartz、Cache、FreeMarker、Velocity 等常见库的 Spring 化封装。
- **计划任务与脚本支持**：包含 `TaskScheduler`, `MethodInvokingJobDetailFactoryBean`, `ScriptFactoryPostProcessor` 等组件。
- **消息/模板国际化扩展**：加强对 `MessageSource`, `ReloadableResourceBundleMessageSource`、模板引擎的支持。

## 应用场景
- 构建需要邮件通知、调度、缓存或模板渲染的应用。
- 为 legacy 库添加 Spring 式配置体验（BeanDefinition/FactoryBean）。
- 快速在项目中引入 FreeMarker、Velocity、JasperReports 等模板渲染方案。

## 快速上手
1. 根据需求选择子功能包，如 `org.springframework.mail`, `org.springframework.cache`, `org.springframework.scheduling`。
2. 在配置类中声明 `JavaMailSenderImpl`, `ThreadPoolTaskScheduler` 等 Bean。
3. 使用 `./gradlew :spring-context-support:test --tests '*MailSenderTests'` 或其它相关测试验证。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Gradle、所需第三方库（邮件服务器、Quartz 数据库等）。
- 建议在本地准备 SMTP 测试账号、内存数据库或嵌入式调度器。

### 构建与验证
- 编译：`./gradlew :spring-context-support:compileJava`。
- 测试：`./gradlew :spring-context-support:test`，可通过 `-Dspring.mail.testserver=localhost` 注入自定义属性。
- 发布：`./gradlew :spring-context-support:publishToMavenLocal`。

### 示例运行
- 邮件发送：
  ```java
  JavaMailSender sender = ctx.getBean(JavaMailSender.class);
  sender.send(mimeMessage -> {
      mimeMessage.setSubject("Hi");
      mimeMessage.setText("demo");
  });
  ```
- Quartz 调度：定义 `JobDetail` + `Trigger` Bean，由 `SchedulerFactoryBean` 管理。

### 调试技巧
- 开启 `org.springframework.mail`、`org.springframework.scheduling` DEBUG 日志。
- 使用 `MockJavaMailSender`, `ConcurrentTaskExecutor` 等测试替身简化调试。
- 对 FreeMarker/Velocity 模板设置 `checkTemplateLocation=true`，快速发现路径问题。

### 常见问题自检
- **依赖缺失**：确保 Gradle/Maven 中引入所需第三方实现（如 `com.sun.mail:jakarta.mail`）。
- **时区/cron 偏差**：统一设定 `TimeZone`，并在测试中 lock 到固定值。
- **模板编码异常**：设置 `defaultEncoding`，并确认资源文件保存为 UTF-8。
