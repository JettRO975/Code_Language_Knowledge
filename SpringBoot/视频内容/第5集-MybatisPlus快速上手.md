---
tags:
  - SpringBoot
  - 视频内容
  - 第5集
  - MyBatis-Plus
---

# 第5集 MybatisPlus快速上手

> 对应视频 **P6：MybatisPlus快速上手**。教程录制于 2022 年（Spring Boot 2.x + MyBatis-Plus 3.4.2），我的项目是 **Spring Boot 4.2.0 + MyBatis-Plus 3.5.19**。

## 教程讲了什么

### 1. 加三个依赖

```xml
<!-- MyBatisPlus -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.4.2</version>
</dependency>

<!-- MySQL 驱动 -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>5.1.47</version>
</dependency>

<!-- Druid 连接池 -->
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid-spring-boot-starter</artifactId>
    <version>1.1.20</version>
</dependency>
```

### 2. 配数据源（application.properties）

```properties
spring.datasource.type=com.alibaba.druid.pool.DruidDataSource
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/mydb?useSSL=false
spring.datasource.username=root
spring.datasource.password=root
mybatis-plus.configuration.log-impl=org.apache.ibatis.logging.stdout.StdOutImpl
```

### 3. 启动类加 @MapperScan

```java
@SpringBootApplication
@MapperScan("com.example.demo.mapper")
```

### 4. 写实体类

字段对应表列，提供 getter/setter。

### 5. Mapper 继承 BaseMapper

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {
}
```

**一行 SQL 都不写**，就拿到了整套 CRUD。

### 6. Controller 调用

```java
@GetMapping("/user")
public List<User> query() {
    return userMapper.selectList(null);
}

@PostMapping("/user")
public String save(User user) {
    return userMapper.insert(user) > 0 ? "success" : "failed";
}
```

## 我实际写的

和视频结构一致，但按版本做了适配：

| 内容 | 是否写了 |
| --- | --- |
| 三个依赖 | ✅（版本全部替换） |
| 数据源配置 | ✅（改成 YAML） |
| @MapperScan | ✅ |
| User 实体 + @TableId | ✅ |
| UserMapper extends BaseMapper | ✅ |
| selectList / insert | ✅ |

## 我踩到的坑

### 坑 1：三个依赖的版本全都要换

详见 [[MyBatis-Plus入门]] 和 [[数据源与连接池]]。简单说：

| 视频 | 我的项目 |
| --- | --- |
| `mybatis-plus-boot-starter:3.4.2` | `mybatis-plus-spring-boot4-starter:3.5.19` |
| `mysql:mysql-connector-java:5.1.47` | `com.mysql:mysql-connector-j`（Spring Boot 管理，26.10.0） |
| `druid-spring-boot-starter:1.1.20` | `druid-spring-boot-4-starter:1.2.28` |

### 坑 2：主键用了 int

启动警告：

```
This primary key of "id" is primitive !建议使用包装类 in Class: "com.example.demo.entity.User"
```

INSERT 日志里带了 `id` 且值为 0。详见 [[MyBatis-Plus入门]] 的坑 1。

### 坑 3：Controller 返回类型

`public String query()` 里 `return list`（`List<User>`）会编译失败，改成 `public List<User> query()` 才能返回 JSON。

## 这一集的产物

- 接口：
  - `GET /user` → 返回全部用户（JSON 数组）
  - `POST /user` → 新增用户（表单参数）
- 数据库：`mydb.user` 表

## 相关

- [[MyBatis-Plus入门]]
- [[数据源与连接池]]
- [[第4集-RESTful与Swagger]]（上一集）