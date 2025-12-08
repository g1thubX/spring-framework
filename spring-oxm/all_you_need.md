# spring-oxm 模块 All You Need

## 技术特点
- **对象-XML 映射抽象**：统一包装 JAXB, Castor, XStream, JiBX 等实现，暴露 `Marshaller`/`Unmarshaller` 接口。
- **声明式配置**：通过 `Jaxb2Marshaller`, `XStreamMarshaller` 等 Bean 简化上下文初始化，支持 schema/validation。
- **流式与 DOM 支持**：兼容 `Source`/`Result`, `XMLStreamReader`/`Writer`, `Document` 等多种 XML API。

## 应用场景
- 与 SOAP、批量导入、配置文件等需要 XML 的系统互操作。
- 在 Spring Web Services、Spring Integration、Batch 中复用统一的编组/解组层。
- 需要在微服务间交换 XML 文档并保持类型安全。

## 快速上手
1. 根据需求选择具体实现（如 JAXB）。在配置类中声明 `Jaxb2Marshaller`，设置 contextPath 或 classesToBeBound。
2. 在服务中注入 `Marshaller`/`Unmarshaller`，调用 `marshal(Object, Result)` 与 `unmarshal(Source)`。
3. 执行 `./gradlew :spring-oxm:test --tests '*MarshallerTests'` 验证。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17（含 JAXB API）、所需 XML 库依赖、Gradle。
- 若涉及 schema 校验，准备 `.xsd` 文件并放入 classpath。

### 构建与验证
- 编译：`./gradlew :spring-oxm:compileJava`。
- 测试：`./gradlew :spring-oxm:test`。
- 发布：`./gradlew :spring-oxm:publishToMavenLocal`。

### 示例运行
```java
Jaxb2Marshaller marshaller = new Jaxb2Marshaller();
marshaller.setClassesToBeBound(Order.class);
StringResult result = new StringResult();
marshaller.marshal(order, result);
```

### 调试技巧
- 在 marshaller 上启用 `setSchema` 进行校验，结合 `ValidationEventHandler` 输出详细错误。
- 打开 `logging.level.org.springframework.oxm=DEBUG` 查看序列化细节。
- 若使用自定义的 XMLStreamWriter，确保字符编码一致。

### 常见问题自检
- **ClassNotFound**：确认运行时类路径包含实际的 OXM 实现（如 `com.thoughtworks.xstream:xstream`）。
- **命名空间错误**：在 marshaller 上设置 `setMarshallerProperties(Collections.singletonMap(Marshaller.JAXB_FORMATTED_OUTPUT, true))` 并检查输出。
- **性能瓶颈**：重用 marshaller 实例，避免每次重新创建 context；必要时启用 StAX。
