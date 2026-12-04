---
tags:
  - SpringBoot
  - 原理
  - Swagger
  - OpenAPI
---

# 接口文档Swagger

> 概念课笔记，对应视频 **P5**（[[第4集-RESTful与Swagger]]）。

## 先分清三个名字

| 名字 | 是什么 |
| --- | --- |
| **OpenAPI** | 一份接口描述的**规范**（OpenAPI 3.x），用 JSON/YAML 写清楚每个接口的路径、参数、返回值 |
| **Swagger** | 围绕这份规范的一套**工具链**（Swagger UI 页面、代码生成等） |
| **Swagger UI** | 那个能在浏览器里点着调接口的网页 |

现在说「接口文档」基本都是指 **OpenAPI + Swagger UI**。

> 历史包袱：早期的「Swagger 2.0 规范」后来改名叫「OpenAPI 3.0」。所以老教程里的 `@Api`、`@ApiOperation` 是 Swagger 2 时代的注解，和现在的 `@Operation` 不是一套。

## 两种集成方案：Springfox 已死

| 方案 | 状态 | 能用在 Spring Boot 4 吗 |
| --- | --- | --- |
| `springfox-swagger2` + `springfox-swagger-ui` | 早已停止维护 | **不能** |
| `knife4j`（基于 springfox 的国产增强） | 依赖 springfox | 老版本不能 |
| **springdoc-openapi** | 活跃维护 | **能** |

**视频是 2022 年的，用的是 springfox / knife4j。** 直接抄到 Spring Boot 4 上，启动时会报类似这样的错：

```text
Failed to start bean 'documentationPluginsBootstrapper';
nested exception is java.lang.NullPointerException
```

看到这个就知道是版本不兼容，不是你代码写错。

## version 对应关系（记这张表）

| springdoc-openapi | 对应 Spring Boot |
| --- | --- |
| v1.x | Spring Boot 2.x / 1.x |
| v2.x | Spring Boot 3.x |
| **v3.x** | **Spring Boot 4.x** |

我的项目是 Spring Boot 4.2.0，所以要 **springdoc 3.x**。截至 2026-12，最新是 **3.2.1**（构建于 Spring Boot 4.2.0，2026-11-19 发布）。

## 接入（Spring Boot 4）

pom 加一个依赖，**不用写任何配置类**：

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.2.1</version>
</dependency>
```

启动后访问：

| 地址 | 内容 |
| --- | --- |
| `http://localhost:8080/swagger-ui.html` | 可视化接口文档 + 在线调试 |
| `http://localhost:8080/v3/api-docs` | OpenAPI 描述（JSON） |
| `http://localhost:8080/v3/api-docs.yaml` | 同上（YAML） |

## 常用注解

springdoc 用的是 **swagger-core v3** 的注解（包名 `io.swagger.v3.oas.annotations`）：

| 注解 | 用在哪 | 作用 |
| --- | --- | --- |
| `@Tag` | 类 | 给一组接口起名（如「用户管理」） |
| `@Operation` | 方法 | 描述这个接口的用途 |
| `@Parameter` | 参数 | 描述参数的含义、是否必填 |
| `@Schema` | 类 / 字段 | 描述数据模型 |
| `@ApiResponse` | 方法 | 描述响应码和响应体 |

```java
@Tag(name = "用户管理")
@RestController
public class UserController {

    @Operation(summary = "根据 id 查用户")
    @GetMapping("/users/{id}")
    public User get(@Parameter(description = "用户 id") @PathVariable Long id) { ... }
}
```

> 老教程里的 `@Api` / `@ApiOperation` / `@ApiModelProperty` 属于 Swagger 2 规范，在 springdoc 里对不上，别混用。

## 它能给你什么

1. **自动同步**：接口改了，文档跟着改，不会像手写 Word 那样过期
2. **在线调试**：不用 Postman，直接在网页上填参数点 Execute
3. **前后端契约**：前端照着文档写，减少扯皮

## 生产环境要关掉

Swagger UI 会把你的接口全部暴露出来。上线时建议关闭：

```yaml
springdoc:
  api-docs:
    enabled: false
  swagger-ui:
    enabled: false
```

或者用 profile 只在开发环境开。

## 常见误区

1. **以为 Swagger 就是那个网页**：网页只是 UI，核心是 OpenAPI 描述文件
2. **在 4.x 抄 2.x 的依赖**：会启动失败，见上面的报错
3. **上线不关**：等于把接口清单送给别人
4. **依赖 `springdoc-openapi-ui`**：3.x 里 artifactId 改成了 `springdoc-openapi-starter-webmvc-ui`，写错了会拉不到依赖

## 相关

- [[第4集-RESTful与Swagger]]
- [[RESTful架构]]
- [[项目依赖与starter]]
- [[HTTP状态码]]