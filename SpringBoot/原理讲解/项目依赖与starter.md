---
tags:
  - SpringBoot
  - 原理
  - 依赖
---

# 项目依赖与starter

> 本篇是原理讲解，对应视频里的 [[第1集-Web入门]]。

## starter 是什么

**starter = 一组常用依赖的打包集合。** 加一个 starter，等于一次性引入"这类功能需要的所有 jar"，并且版本互相兼容，不用自己一个个挑版本。

## spring-boot-starter（基础）

| 组件 | 作用 |
| --- | --- |
| `spring-boot-autoconfigure` | 自动配置引擎（`@SpringBootApplication` 的核心） |
| `spring-boot-starter-logging` | Logback 日志 |
| `snakeyaml` | 解析 `application.yml` |
| `jakarta.annotation-api` | `@PostConstruct` 这类注解 |

## spring-boot-starter-webmvc（Web）

**4.x 改名**：Spring Boot 4 里 `spring-boot-starter-web` 已弃用，改叫 `spring-boot-starter-webmvc`。教程写的 `web` 在当时是对的。

| 组件 | 作用 |
| --- | --- |
| `spring-boot-starter` | 基础（见上，**自动传递进来**） |
| `spring-boot-starter-tomcat` | 内嵌 Tomcat |
| `spring-boot-starter-jackson` | JSON 序列化 |
| `spring-boot-http-converter` | HTTP 消息转换 |
| `spring-boot-webmvc` | Spring MVC 本体 |

## 依赖传递：不要重复声明

因为 `starter-webmvc` 已经依赖了 `starter`，pom 里再单独写一行 `spring-boot-starter` **是冗余的**。

> 实测：删掉该依赖后 `mvn clean compile` 仍 BUILD SUCCESS。

`mvn dependency:tree` 可以直接看真实依赖树，是排查"依赖到底从哪来的"最可靠的手段。

## optional 是什么意思

```xml
<optional>true</optional>
```

写给**下游使用者**：别人依赖你的项目时，Maven 不会把 devtools 传给他。

对本项目自己运行没有影响。devtools 是开发期工具，不该污染别人的 classpath，也不该进生产包。

## 内嵌 Tomcat vs 外部 Tomcat

| | 外部 Tomcat（传统 Web 课） | 内嵌 Tomcat（Spring Boot） |
| --- | --- | --- |
| 形态 | 独立程序，下载安装 | 一堆 jar，打进应用 |
| 配置 | 改 `conf/server.xml` | 改 `application.yml` |
| 部署 | 打 war 丢进 `webapps` | 直接 `java -jar` |
| 启动 | 先起 Tomcat，再加载应用 | `main` 一跑，Tomcat 跟着起来 |

## 端口：为什么叫 server.port

```yaml
server:
  port: 9090
```

Spring Boot 把 Web 服务器抽象成 `server`，**Tomcat 只是默认实现**。换成 Jetty / Undertow 时这个配置不用动——这就是不叫 `tomcat.port` 的原因。

## 踩过的坑

### 坑 1：starter 重复声明

**现象**：pom 里同时写了 `spring-boot-starter` 和 `spring-boot-starter-webmvc`。
**原因**：webmvc 已经传递依赖了 starter。
**做法**：只留实现功能必须的那个；不确定就用 `mvn dependency:tree` 查。

### 坑 2：照抄教程的旧 starter 名

**现象**：教程写 `spring-boot-starter-web`，新版项目里被标记为已弃用。
**原因**：Spring Boot 4 做了模块化拆分与重命名。
**做法**：以 [Spring Initializr](https://start.spring.io) 生成的名称为准，不要手抄旧教程的 artifactId。

### 坑 3：以为「有 Web 依赖 = 会启动 Tomcat」

**现象**：以为删掉 web starter 只是"没法写接口"。
**实际**：删掉后 `@RestController` 等注解的类都找不到了，**编译直接失败**；如果连 Controller 也删掉，应用会以"非 Web 应用"启动，`main` 跑完进程立刻退出。

## 相关

- [[第1集-Web入门]]
- [[注解与组件扫描]]
- [[热部署原理]]