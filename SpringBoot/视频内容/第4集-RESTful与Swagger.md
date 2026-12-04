---
tags:
  - SpringBoot
  - 视频内容
  - 第4集
---

# 第4集 RESTful与Swagger

> 对应视频 **P5：RESTful服务+Swagger**。
> 这一集**没有写代码**，老师只是演示讲解，属于概念课。

## 教程讲了什么

根据视频标题和内容定位，这一集演示了两件事：

1. **RESTful 服务**：用 REST 风格设计接口（资源、URI、HTTP 方法）
2. **Swagger**：自动生成接口文档，在线调试接口

老师是「演示 + 讲解」，没有要求跟着写代码，所以项目里没有留下这一集的产出。

## 需要注意的版本问题

教程是 2022 年的 Spring Boot 2.x，那一代的 Swagger 集成通常是：

- `springfox-swagger2` + `springfox-swagger-ui`（Swagger 2.0 规范）
- 或者 `knife4j` 这类国产增强

**这些在 Spring Boot 4 上全部跑不起来。** Springfox 项目早已停止维护，强行引入会在启动阶段报错（例如 `documentationPluginsBootstrapper` 相关异常）。

正确的选择是 **springdoc-openapi 3.x**，详见 [[接口文档Swagger]]。

## 我的情况

没有写代码，只做了概念理解。

## 这一集的核心

| 主题 | 一句话 |
| --- | --- |
| RESTful | **用 URL 表示资源，用 HTTP 方法表示动作** |
| Swagger | 根据代码自动生成接口文档，还能在线调接口 |

## 相关

- [[RESTful架构]]
- [[接口文档Swagger]]
- [[第3集-静态资源与文件上传]]（上一集）