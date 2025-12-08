# spring-webmvc 模块 All You Need

## 技术特点
- **Servlet MVC 框架**：`DispatcherServlet`, `HandlerMapping`, `HandlerAdapter`, `ViewResolver` 构成经典的前端控制器模式。
- **注解驱动开发**：`@Controller`, `@RequestMapping`, `@InitBinder`, `@ControllerAdvice`, `@ResponseBody` 等注解 API。
- **丰富的视图与数据绑定**：内建 JSON/XML 消息转换、表单验证、国际化、拦截器链、异步 `DeferredResult`/`Callable` 支持。

## 应用场景
- 构建传统 MVC 网站、RESTful API、后台管理系统。
- 需要在 Servlet 容器中复用 Spring MVC 丰富的生态（拦截器、数据绑定、安全集成等）。
- 在企业中维护大量的 JSP/Thymeleaf/FreeMarker 视图应用。

## 快速上手
1. 注册 `DispatcherServlet`（Spring Boot 自动完成），配置 `@EnableWebMvc` 或 `WebMvcConfigurer`。
2. 编写 `@Controller` 类并使用 `MockMvc` 进行单元测试。
3. 运行 `./gradlew :spring-webmvc:test --tests '*RequestMappingHandlerAdapterTests'` 了解框架行为。

## 部署 · 运行 · 调试手册
### 环境准备
- JDK 17、Servlet 5.0+ 容器（Tomcat/Jetty）、Gradle。
- 模板引擎（Thymeleaf, JSP, FreeMarker）按需安装。

### 构建与验证
- 编译：`./gradlew :spring-webmvc:compileJava`。
- 测试：`./gradlew :spring-webmvc:test`。
- 发布：`./gradlew :spring-webmvc:publishToMavenLocal`。

### 示例运行
```java
@Controller
public class GreetingController {
  @GetMapping("/greet")
  public String greet(Model model) {
     model.addAttribute("message", "Hello");
     return "greeting";
  }
}
```
- Web.xml 注册或通过 Spring Boot 自动配置。

### 调试技巧
- 开启 `logging.level.org.springframework.web.servlet=DEBUG` 查看映射。
- 使用 `MockMvcBuilders.webAppContextSetup(context)` 复现生产问题。
- 在 `HandlerMethodArgumentResolver`、`HandlerMethodReturnValueHandler` 自定义逻辑中设置断点。

### 常见问题自检
- **404/405**：检查 `RequestMapping` 路径、HTTP 方法、参数条件是否匹配。
- **乱码/编码**：设置 `CharacterEncodingFilter`，确保 `produces/consumes` 指定 charset。
- **视图解析失败**：确认 `InternalResourceViewResolver` 前缀/后缀配置，以及模板存放路径。
