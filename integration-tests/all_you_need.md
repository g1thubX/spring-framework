# integration-tests 模块 All You Need

## 技术特点
- **跨模块回归套件**：收录 `spring-web`, `spring-r2dbc`, `spring-messaging` 等模块的端到端测试，验证真实容器/服务下的行为。
- **基于 Spring Test 基础设施**：大量应用 `@SpringJUnitConfig`、`TestRestTemplate`、`WebTestClient` 等组件，保证测试代码贴近用户使用方式。
- **容器化依赖**：常通过 `Testcontainers`、`docker-compose` 或嵌入式 broker 启动数据库、消息中间件，确保可重复执行。

## 应用场景
- 在复现 issue 时快速搭建最小化集成测试，提交 PR 附带验证。
- 执行冒烟/回归套件，确保多模块联动功能（如事务 + ORM + Web 层）保持兼容。
- 为文档/示例提供可执行的参考实现。

## 快速上手
1. 浏览 `src/test/java` 下的包结构（通常按模块/场景分类），挑选与需求相近的示例代码。
2. 依赖新的外部服务时，在 `integration-tests` 目录下添加 `docker-compose` 或 `Testcontainers` 配置，确保自动化。
3. 通过 `./gradlew :integration-tests:test --tests '*YourScenarioTests'` 迭代，必要时配合 `-PskipDocker=false` 等自定义属性。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Docker（包含 Compose V2）、可访问的本地端口。
- 如果使用本地数据库/broker，请提前创建测试账号并同步到 `.properties`/`.yaml`。

### 构建与执行
- 全量执行：`./gradlew :integration-tests:test`，可加 `--info --parallel` 观察依赖服务启动日志。
- 精准执行：`./gradlew :integration-tests:test --tests 'org.springframework.test.r2dbc.*'`。
- 生成报告：测试完成后查看 `integration-tests/build/reports/tests/test/index.html`。

### 运行示例/服务
- 若使用 `docker-compose`, 先执行 `docker compose up -d`，待端口就绪后再运行测试；完成后 `docker compose down` 释放资源。
- 对 Testcontainers，可通过环境变量 `TESTCONTAINERS_RYUK_DISABLED=true` 控制清理策略，提升 CI 稳定性。

### 调试技巧
- 使用 `./gradlew :integration-tests:test --debug-jvm` 并在 IDE Remote Attach。
- 启用 `SPRING_PROFILES_ACTIVE=debug`（或自定义 profile）打印更详尽日志。
- 结合 `TestExecutionListener` 在 before/after hooks 输出自定义诊断信息。

### 常见问题自检
- **端口冲突**：修改 `docker-compose`/`Testcontainers` 暴露端口，或设置 `TC_HOST=` 指定宿主。
- **环境变量缺失**：在 `gradle.properties` 或 CI secret 中补充；测试代码中通过 `Assume` 明确依赖。
- **执行时间过长**：使用 `--tests` 或 `@Category` 聚焦，或者并行拆分多进程执行。
