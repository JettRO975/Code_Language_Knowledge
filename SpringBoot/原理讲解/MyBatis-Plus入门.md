---
tags:
  - SpringBoot
  - 原理
  - MyBatis-Plus
  - 数据库
---

# MyBatis-Plus入门

> 原理讲解，对应视频 **P6**（[[第5集-MybatisPlus快速上手]]）。

## MyBatis-Plus 是什么

**MyBatis 的增强工具**：不改变 MyBatis 的用法，只是把最常见的 CRUD 自动生成好，省掉大量重复的 XML 和 SQL。

核心一句话：**继承 `BaseMapper<T>`，一行 SQL 不写就有全套增删改查。**

## 依赖必须按 Spring Boot 版本选

| 你的 Spring Boot | 用哪个 starter |
| --- | --- |
| 2.x | `mybatis-plus-boot-starter` |
| 3.x | `mybatis-plus-spring-boot3-starter` |
| **4.x** | **`mybatis-plus-spring-boot4-starter`** |

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
    <version>3.5.19</version>
</dependency>
```

**官方自 3.5.13 起支持 Spring Boot 4**（[安装文档](https://baomidou.com/getting-started/install/)）。用错 starter，启动时会报找不到自动配置类，或者干脆连不上数据库。

## 三步接入

### 1. 启动类加 @MapperScan

```java
@SpringBootApplication
@MapperScan("com.example.demo.mapper")
```

（也可以在每个 Mapper 上写 `@Mapper`，两种选一种，别重复。）

### 2. Mapper 继承 BaseMapper

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {
}
```

### 3. 实体类对应表

```java
public class User {
    @TableId(type = IdType.AUTO)
    private Integer id;
    private String username;
    private String password;
    private String phone;
    // getter / setter
}
```

## BaseMapper 送你的方法

| 方法 | 生成的 SQL |
| --- | --- |
| `selectList(wrapper)` | `SELECT id,username,... FROM user [WHERE ...]` |
| `selectById(id)` | `SELECT ... WHERE id = ?` |
| `insert(entity)` | `INSERT INTO user (...) VALUES (...)` |
| `updateById(entity)` | `UPDATE user SET ... WHERE id = ?` |
| `deleteById(id)` | `DELETE FROM user WHERE id = ?` |
| `selectCount(wrapper)` | `SELECT COUNT(*) FROM user [WHERE ...]` |

## SQL 是怎么生成的

```
启动时：
  扫描 @MapperScan 指定的包
    ↓
  找到继承 BaseMapper 的接口
    ↓
  反射读泛型 <User> → 拿到实体类
    ↓
  读 User 的字段 → 得到列名
    ↓
  类名首字母小写 → 默认表名 user
    ↓
  动态生成每个方法的 SQL（MappedStatement）
```

所以：

- **表名对不上** → 加 `@TableName("真正的表名")`
- **列名对不上** → 加 `@TableField("真正的列名")`
- **主键没认出来** → 加 `@TableId`

## 条件查询：QueryWrapper

`selectList(null)` 的 `null` 表示**没有条件**。要加条件就传 Wrapper：

```java
QueryWrapper<User> wrapper = new QueryWrapper<>();
wrapper.gt("id", 2);              // id > 2
wrapper.like("username", "张");    // username like '%张%'
wrapper.orderByDesc("id");        // ORDER BY id DESC
userMapper.selectList(wrapper);
```

Wrapper 是 P7 的重点，先记住名字。

## SQL 日志

```yaml
mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```

开启后控制台会打印：

```
==>  Preparing: SELECT id,username,password,phone FROM user
==> Parameters: 
<==      Total: 4
```

**学习阶段一定要开**，你能直接看到它生成的 SQL，比看文档快。

## 踩过的坑

### 坑 1：主键不要用基本类型

**现象**：启动警告

```
This primary key of "id" is primitive !建议使用包装类
```

INSERT 日志里带了 `id` 且值是 `0`。

**原因**：`int` 是基本类型，不能为 null，**默认值是 0**。MyBatis-Plus 判断字段"有没有值"用的是"是否不为 null"，`int` 永远不为 null（默认 0），所以它认为你手动指定了主键，把 0 拼进了 INSERT。

**后果**：MySQL 会对自增列的 0 特殊处理（生成下一个自增值），这次碰巧对了；但如果 SQL 模式改成 `NO_AUTO_VALUE_ON_ZERO`，就会真的插入 id=0。

**做法**：主键用包装类

```java
private Integer id;   // ✅ 未设置时是 null，MP 会跳过这个字段
```

改完 INSERT 就变成 `INSERT INTO user ( username, password, phone ) VALUES ( ?, ?, ? )`。

### 坑 2：@TableId 不是必须，但有前提

字段叫 `id` 时，MP 默认就把它当主键，不写 `@TableId` 也能用。

但如果主键叫 `userId`，就必须写：

```java
@TableId("user_id")
private Integer userId;
```

### 坑 3：Controller 返回类型写错

```java
public String query() { return userMapper.selectList(null); }  // ✗ 编译错误
public List<User> query() { return userMapper.selectList(null); }  // ✓ 自动转 JSON
```

### 坑 4：starter 用错版本

Spring Boot 4 用了 3.x 的 starter，启动会报 `Failed to start bean` 或找不到 mapper。

**对照表**：SB4 → `mybatis-plus-spring-boot4-starter`。

## 相关

- [[第5集-MybatisPlus快速上手]]
- [[数据源与连接池]]
- [[参数绑定机制]]
- [[HTTP请求方法]]