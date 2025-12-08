# framework-docs 模块 All You Need

## 技术特点
- **Antora 文档站点**：`antora-playbook.yml` 配置官方参考指南、API 文档与多版本导航，结合 Asciidoc 组件化输出。
- **Node.js 构建链**：`package.json` 定义了 UI 构建、Lint、Live Reload 等脚本，便于前端团队扩展主题与交互。
- **Gradle 集成**：`framework-docs.gradle` 把 Antora、Javadoc/Dokka 聚合到统一的 `./gradlew :framework-docs:antora` 任务，可在 CI 中和主工程同生命周期执行。

## 应用场景
- 维护多语言参考文档、API 变更日志、示例片段，输出发布站点。
- 为企业定制 Spring 文档（增加定制组件/主题）或构建内部知识库。
- 在回归过程中编写“问题复现指南”，以文档驱动测试/开发。

## 快速上手
1. 安装 Node.js 18+ 与 Yarn（或 PNPM），执行 `yarn install` 拉取 Antora UI 依赖。
2. 在 `modules/ROOT/pages` 或其他组件目录编写 `.adoc` 文档，利用 `src` 目录中的 UI 资源调优主题。
3. 运行 `./gradlew :framework-docs:antoraPreview` 或 `npx antora --watch antora-playbook.yml` 即时预览。

## 部署 · 运行 · 调试手册
### 环境准备
- Node.js 18+、Yarn 4+、Java 17（Gradle 任务需要），以及可选的 Ruby（若启用额外 Asciidoctor 扩展）。
- 设置环境变量 `ANTORA_CACHE_DIR` 指向可写路径以加速重复构建。

### 构建与发布
- 本地快速预览：`yarn start`（自定义脚本）或 `npx antora --watch antora-playbook.yml`，浏览器访问 `http://localhost:8080`。
- 产出静态站点：`./gradlew :framework-docs:antora`，生成在 `build/site`；可通过 `netlify deploy --dir build/site` 或推送到静态托管平台。
- 集成 API Docs：运行 `./gradlew :docs:aggregateJavadoc` 后在 `antora-playbook.yml` 中引用生成目录。

### 调试技巧
- 打开 `ANTORA_LOG_LEVEL=debug` 查看组件装配详情；
- 使用 `yarn lint:adoc`（如自定义）检查无效引用或属性；
- 若 UI 构建失败，删除 `.cache`、`node_modules` 并重新安装。

### 常见问题自检
- **自定义 snippet 未渲染**：确认 `source-highlighter`、`attributes` 在 `antora.yml` 中启用，并检查 `include::` 路径。
- **站点链接 404**：运行 `antora-lunr` 或 `antora collect` 校验导航，必要时在 `nav.adoc` 中补充条目。
- **CI 构建超时**：启用 `ANTORA_CACHE_DIR` 并在 pipeline 中缓存 `node_modules` 与 `build/site`，或通过 `--stacktrace` 分析具体瓶颈。
