---
tags:
  - SpringBoot
  - 索引
---

# SpringBoot

Spring Boot 学习笔记。跟的是 B 站《1天搞定SpringBoot+Vue全栈开发》（2022 年，Spring Boot 2.x），实际项目跑在 **Spring Boot 4.2.0**，跨了两个大版本，差异处已标注。

- 课程进度、集数与分P对应关系、版本差异预警：见 [[课程大纲]]

笔记分两类，用途不同：

| 类别 | 内容 | 什么时候看 |
| --- | --- | --- |
| **视频内容** | 老师讲的操作、代码、强调的点，按集数组织 | 回想"这集学了什么" |
| **原理讲解** | 为什么这样、机制是什么、踩过什么坑，按主题组织 | 查漏、深挖 |

## 视频内容（按集数）

- [[第1集-Web入门]] —— Initializr 建项目、第一个接口、devtools 热部署
- [[第2集-路由映射与参数传递]] —— `@RequestMapping`、`@RequestParam`、GET / POST 参数
- [[第3集-静态资源与文件上传]] —— 静态资源访问、`MultipartFile` 上传、拦截器（仅演示）
- [[第4集-RESTful与Swagger]] —— RESTful 风格、接口文档（概念课，未写代码）
- [[第5集-MybatisPlus快速上手]] —— 依赖适配、BaseMapper 通用 CRUD、数据源配置
- [[第6集-多表查询与字段映射]] —— @Results/@One/@Many 字段与关联映射（仅了解，未写代码）

## 原理讲解（按主题）

### 依赖与结构

- [[项目依赖与starter]] —— starter 体系、依赖传递、optional、内嵌 Tomcat、端口

### Web 开发

- [[注解与组件扫描]] —— `@SpringBootApplication` 三注解、扫描范围、`@RestController`
- [[参数绑定机制]] —— `@RequestParam`、无注解默认解析、`-parameters`、表单与对象绑定
- [[静态资源访问]] —— `static-path-pattern`（入口）与 `static-locations`（仓库）
- [[文件上传]] —— `MultipartFile`、`getRealPath` 的坑、大小限制、安全隐患
- [[拦截器]] —— `HandlerInterceptor` 三个方法与执行顺序
- [[HTTP状态码]] —— 404 / 405 / 400 / 415 / 500 的区别与排查顺序

### 接口设计

- [[RESTful架构]] —— 资源、URI 设计、HTTP 方法语义、幂等性
- [[HTTP请求方法]] —— GET 与 POST 的六个区别、POST 的本质、幂等性
- [[接口文档Swagger]] —— OpenAPI、Springfox 已停更、springdoc 3.x 版本对应

### 数据库

- [[MyBatis-Plus入门]] —— BaseMapper、SQL 生成原理、QueryWrapper、主键类型坑
- [[MyBatis多表查询与字段映射]] —— @Results/@One/@Many、N+1 问题、JOIN 替代、分页
- [[手写SQL还是ORM]] —— 单表用框架、多表手写 SQL 的取舍与三条红线
- [[数据源与连接池]] —— DataSource、连接池、Druid、URL 参数、连接失败排查

### 配置与工具

- [[热部署原理]] —— 双类加载器、IDEA 设置、YAML 语法

## 推荐用法

学完一集，先看对应的「视频内容」回忆一遍，再顺着文末的链接翻「原理讲解」里相关的那篇。两类笔记互为双链。

## 相关

- [[网络编程]] —— HTTP、端口、协议基础
- [[异常]] —— 服务端 500 的来源