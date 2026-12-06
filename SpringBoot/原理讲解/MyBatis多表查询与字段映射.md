---
tags:
  - SpringBoot
  - 原理
  - MyBatis
  - 数据库
---

# MyBatis多表查询与字段映射

> 原理讲解，对应视频 **P7**（[[第6集-多表查询与字段映射]]）。

## 一、字段映射：什么时候需要 @Results

MyBatis 默认会**按列名自动匹配属性名**（忽略大小写和下划线），所以多数情况下你不用写任何映射：

| 数据库列 | 实体属性 | 需要 @Result 吗 |
| --- | --- | --- |
| `id` | `id` | 不需要 |
| `user_name` | `userName` | 不需要（自动下划线转驼峰，需开启 `map-underscore-to-camel-case`） |
| `birthday` | `birthday` | 不需要 |
| `birthday` | `birth` | **需要** |
| `u.username` | `username` | 通常需要（多表时列名可能重复） |

**结论**：字段名对得上就别写 `@Results`，纯属自找麻烦。

全局开启下划线转驼峰：

```yaml
mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true   # 默认就是 true
```

## 二、@One / @Many 是什么

| 注解 | 关系 | 对应 XML 标签 | 返回类型 |
| --- | --- | --- | --- |
| `@One` | 一对一 | `<association>` | 单个对象 |
| `@Many` | 一对多 | `<collection>` | `List<对象>` |

```java
@Result(column = "id", property = "orders", javaType = List.class,
        many = @Many(select = "com.example.mp.demo.mapper.OrderMapper.selectByUid"))
```

意思是：查完用户后，拿用户的 `id` 去调 `OrderMapper.selectByUid(id)`，把结果塞进 `orders` 字段。

## 三、这套东西的代价：N+1 查询

上面的写法看起来很方便，但执行的 SQL 是这样的：

```sql
SELECT * FROM t_user;                          -- 1 次
SELECT * FROM t_order WHERE uid = 1;           -- 查第 1 个用户的订单
SELECT * FROM t_order WHERE uid = 2;           -- 查第 2 个用户的订单
SELECT * FROM t_order WHERE uid = 3;           -- 查第 3 个用户的订单
...
```

**1 次查用户 + N 次查订单 = N+1 次查询。**

如果用户有 1000 个，就是 1001 次数据库往返。这就是著名的 **N+1 查询问题**，是性能杀手。

## 四、更常见的做法：手写 JOIN

一条 SQL 解决：

```sql
SELECT u.id, u.username, u.password,
       o.id AS order_id, o.amount, o.create_time
FROM t_user u
LEFT JOIN t_order o ON o.uid = u.id
```

然后在 Mapper 里用 `@Results` 把 `order_id` 映射到订单对象，或者直接用一个 VO 接收。

**一次查询、一次往返，性能差一个数量级。**

## 五、到底该用哪种？决策表

| 场景 | 推荐做法 | 理由 |
| --- | --- | --- |
| 单表 CRUD | `BaseMapper` 的 `selectList` / `insert` | 零 SQL，最快 |
| 单表条件查询 | `QueryWrapper` / `LambdaQueryWrapper` | 不用拼 SQL，且防注入 |
| 多表关联（简单） | **手写 SQL + `@Select`** | 直观、一条 SQL 搞定 |
| 多表关联（复杂） | **XML 里写 SQL** | 可读性、可维护性最好 |
| 返回结构和表不一致 | `@Results` 映射到 VO | 必须手动映射 |
| 一对一/一对多 | 了解即可，**优先 JOIN** | `@Many` 有 N+1 风险 |

**一句话**：`@Results` / `@One` / `@Many` 是「知道有这回事」的级别，真正写业务时，**JOIN + 手写 SQL 更常见**。

## 六、但如果选手写 SQL，有几个红线

### 1. 用 `#{}`，不要用 `${}`

```java
@Select("select * from user where username = #{name}")   // ✅ 预编译，防注入
@Select("select * from user where username = '${name}'") // ❌ 字符串拼接，SQL 注入
```

### 2. 不要把 SQL 写在 Controller 里

```
Controller（收请求）
   ↓
Service（业务逻辑）
   ↓
Mapper（SQL 在这里）
```

SQL 散落在 Controller 里，后期改一处要翻十个文件。

### 3. 复杂 SQL 放 XML，别塞进注解

注解里的字符串没有语法高亮、没有格式化、不能复用 `<sql>` 片段。超过 10 行的 SQL 就该挪到 XML。

## 七、分页（视频后半段）

MyBatis-Plus 分页需要注册一个拦截器：

```java
@Configuration
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));
        return interceptor;
    }
}
```

用的时候：

```java
Page<User> page = new Page<>(1, 10);   // 第 1 页，每页 10 条
userMapper.selectPage(page, null);
```

> 注意：分页插件依赖 `mybatis-plus-jsqlparser`，某些版本需要单独引依赖。等实际写的时候再核对。

## 相关

- [[第6集-多表查询与字段映射]]
- [[手写SQL还是ORM]]
- [[MyBatis-Plus入门]]
- [[数据源与连接池]]