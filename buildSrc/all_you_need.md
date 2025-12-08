# buildSrc 模块 All You Need

## 技术特点
- **Kotlin DSL 编写的 Gradle 插件**：集中定义编译插件、测试约束、公共依赖版本校验及 Kotlin/JVM 编译参数，保证所有子模块遵循统一规范。
- **自定义任务与约定**：封装诸如 `spring-java-compile`, `spring-check` 等插件，简化子项目 build.gradle.kts，减少重复配置。
- **可测试的基础设施**：`src/main/kotlin` 下的插件代码配套 `src/test/kotlin` 单元测试，通过 TestKit 覆盖关键任务行为。

## 应用场景
- 在新增子模块时即时复用公司级别的编译/发布策略。
- 扩展新的质量门槛（如 SpotBugs、Custom Lint），只需在 buildSrc 中添加插件后即可下发到全部模块。
- 通过 TestKit 在不运行真实构建的情况下验证任务逻辑，提升改动的安全性。

## 快速上手
1. 阅读 `buildSrc/src/main/kotlin` 中现有插件的 `Plugin<Project>` 实现，了解统一约定。
2. 若需新增插件，创建 Kotlin 源文件并在 `build.gradle.kts` 注册，使用 TestKit 编写回归测试。
3. 运行 `./gradlew -p buildSrc test` 或 `./gradlew buildSrc:check`（Gradle 8+ 支持）验证插件，再回到仓库根目录执行常规任务。

## 部署 · 运行 · 调试手册
### 环境准备
- 与主工程一致：JDK 17+、Gradle Wrapper、在 IDE 中启用 Kotlin DSL 支持。
- 建议安装 IntelliJ 的 "Gradle TestKit"、"Kotlin" 插件以获得更佳补全与调试体验。

### 构建与验证
- 在仓库根目录执行 `./gradlew buildSrc:compileKotlin` 可快速检查语法；`./gradlew buildSrc:check` 跑完单测与 ktlint。
- 修改完成后务必运行 `./gradlew help` 或任意子模块任务，确保下游能够解析新的插件。

### 调试技巧
- 对复杂插件可通过 `./gradlew <task> --rerun-tasks --stacktrace -Dorg.gradle.debug=true`，再在 IDE 中 Remote Attach 调试任务图。
- 使用 `println`/`logger.lifecycle` 输出关键变量，配合 `--info` 级别定位问题。

### 常见问题自检
- **Gradle 无法解析插件**：确认 `buildSrc/build.gradle.kts` 中的依赖版本在 `gradle/libs.versions.toml` 内声明，或执行 `./gradlew --refresh-dependencies`。
- **TestKit 找不到样例工程**：检查 `src/test/resources` 是否复制了最小化工程，路径需与 `TemporaryFolder` 配置一致。
- **IDE 不识别 buildSrc**：重新导入 Gradle 工程或删除 `.idea`/`.gradle` 后刷新。
