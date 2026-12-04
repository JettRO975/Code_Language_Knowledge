---
tags:
  - SpringBoot
  - 视频内容
  - 第一集
---

# 第一集 Web入门

> 教程录制于 2022 年（Spring Boot 2.x，依赖用 `spring-boot-starter-web`）。
> 我的项目实际是 **Spring Boot 4.2.0**，差异在文末统一列出。

## 教程讲了什么

### 1. 用 Initializr 建项目

- 打开 [start.spring.io](https://start.spring.io)
- 选 Maven Project、Java
- 填 Group（`com.example`）、Artifact（`demo`）
- 添加依赖：**Spring Web**
- Generate 下载 zip，解压，用 IDEA 打开

### 2. 项目的三个关键位置

| 位置 | 作用 |
| --- | --- |
| `src/main/java/com/example/demo/DemoApplication.java` | 启动类，`main` 方法 |
| `src/main/resources/application.yml`（或 `.properties`） | 配置文件 |
| `pom.xml` | 依赖与构建配置 |

### 3. pom.xml 加 devtools

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <optional>true</optional>
</dependency>
```

### 4. 写第一个接口

```java
@RestController
public class HellowController {

    // http://localhost:8080/hello
    @RequestMapping("/hello")
    public String hello() {
        return "你好";
    }
}
```

### 5. 启动并访问

- 运行 `DemoApplication`
- 浏览器打开 `http://localhost:8080/hello`
- 控制台出现 `Tomcat started on port 8080`，页面显示 `你好`

### 6. 配置热部署

配置文件写：

```yaml
spring:
  devtools:
    restart:
      enabled: true
```

IDEA 里开两个开关：

- `Build project automatically`
- `Registry`（`Ctrl+Shift+Alt+/`）→ `compiler.automake.allow.when.app.running`

**验证方式**：把 `return "你好"` 改成 `return "你好 世界"`，**不点重启**，几秒后刷新浏览器就能看到新内容。

## 我实际写出来的样子

| 项目 | 教程 | 我的项目 |
| --- | --- | --- |
| Web starter | `spring-boot-starter-web` | `spring-boot-starter-webmvc`（4.x 改名） |
| 路由注解 | `@RequestMapping("/hello")` | `@GetMapping("/hello")` |
| 配置文件 | 教程用 yml | 我用 `application.yml`（但第一版写成了 properties 语法，已修） |
| 类名 | `HellowController` | `HellowController`（拼写多了个 w，不影响运行） |

## 这一集的产出

- 接口：`GET /hello` → `你好`
- commit：`第一集结束`（改动是把返回值改成 `你好 世界`，用来验证热部署）

## 我踩到的坑

在 `application.yml` 里写了 `spring.devtools.restart.enabled=true`（properties 语法），加第二行后应用启动即退出。详见 [[热部署原理]] 的坑 1。

## 相关

- [[项目依赖与starter]]
- [[注解与组件扫描]]
- [[热部署原理]]