# Spring Framework 仓库 All You Need

## 技术特点
- **多模块 Gradle 架构**：settings.gradle 统一声明二十多个 spring-* 子模块、BOM 项目与 buildSrc 插件，所有模块共享一致的编译参数（Java 17、Kotlin 2.2+、ErrorProne/Nullaway 规则等）。
- **多语言工具链**：核心代码以 Java/Kotlin 为主，配合 Antora、Node.js、Asciidoctor 生成官方参考文档，buildSrc 中的 Kotlin DSL 负责约束编译及测试形态。
- **平台化发布**：framework-platform 维护依赖对齐，framework-api/BOM 聚合可发布的 API surface，支持 multi-release JAR、AOT hints 与 runtime instrumentation。

## 应用场景
- 构建 Spring Framework 主干源码，验证或扩展容器、数据访问、Web、消息通讯等能力。
- 为企业或开源项目定制 Spring 发行版，输出自研 BOM、API、参考文档与示例。
- 作为调试/回溯 Spring 行为的实验场，通过集成测试复现社区反馈的问题。

## 快速上手
1. **安装依赖**：准备 JDK 17+、Node.js 18+、Yarn 以及可选的 Docker（用于集成测试后端服务）。
2. **同步子模块**：clone 仓库后执行 `./gradlew help` 触发 wrapper 校验与 buildSrc 预编译，确认所有模块可解析。
3. **选择模块迭代**：通过 `./gradlew :spring-web:test`、`:spring-core:compileJava` 等任务针对性构建，或运行 `./gradlew check` 做全量验证。

## 部署 · 运行 · 调试手册
### 环境准备
- 设置 `JAVA_HOME` 指向 JDK17，并将 `./gradlew`、`node`、`yarn` 加入 PATH。
- 可选：通过 `sdkman`/`asdf` 锁定工具版本，确保团队协作的一致性。

### 构建与验证
- **全量构建**：`./gradlew build` 会依次生成各模块 JAR、sources、javadoc，并运行单元+集成测试。
- **增量构建**：使用 `--parallel --configure-on-demand` 提升日常效率，例如 `./gradlew :spring-beans:check --parallel`。
- **发布到本地仓库**：`./gradlew publishToMavenLocal`（或限定模块 `:spring-context:publishToMavenLocal`）供示例/外部项目验证。

### 文档与站点
- 进入 `framework-docs`，执行 `yarn install && ./gradlew :framework-docs:antora` 生成参考指南；使用 `npx antora --watch` 即时预览。

### 调试技巧
- 通过 `./gradlew :module:test --tests '*SpecName' -Dtest.debug` 打开 JDWP 监听，在 IDE 中 Remote Attach。
- 借助 `-Dspring.profiles.active=dev`、`-Dspring.test.constructor.autowire.mode=all` 等 JVM/系统属性复现特定场景。
- 利用 `git bisect` + `./gradlew :module:test` 快速定位回归提交。

### 常见问题自检
- **Gradle 依赖解析失败**：确认代理/镜像设置，或执行 `./gradlew --refresh-dependencies`。
- **测试挂起**：检查是否缺失本地服务（如 RabbitMQ、PostgreSQL），必要时使用 `docker compose -f integration-tests/docker-compose.yml up`。
- **文档构建报错**：删除 `framework-docs/.gradle` 与 `node_modules` 后重试，确保 `yarn.lock` 未被私自修改。
