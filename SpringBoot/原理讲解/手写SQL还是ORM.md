---
tags:
  - SpringBoot
  - 原理
  - MyBatis
  - 决策
---

# 手写SQL还是ORM

> 决策笔记。起因：学完 `@Results` / `@One` / `@Many` 之后，产生了"注解太多记不住，不如老老实实手写 SQL"的想法。

## 先给结论

**不是二选一，是分层用：单表别手写，多表必须手写。**

| 场景 | 用什么 | 理由 |
| --- | --- | --- |
| 单表增删改查 | `BaseMapper`（`selectList` / `insert` / `updateById` / `deleteById`） | 手写是纯重复劳动 |
| 单表条件查询 | `QueryWrapper` / `LambdaQueryWrapper` | 自动处理空值、参数化，防注入 |
| 多表关联 | **手写 SQL + JOIN**（优先 XML，简单的放 `@Select`） | 一条 SQL 解决，性能好 |
| 返回结构 ≠ 表结构 | `@Results` 映射到 VO | 必须手动映射 |
| 一对一 / 一对多 | **优先 JOIN**，`@One/@Many` 了解即可 | `@Many` 有 N+1 风险 |

## 为什么不能全手写

### 1. 单表 CRUD 是重复劳动

30 张表的话，手写就是：

```
每张表 × (查全部 + 按 id 查 + 新增 + 改 + 删) = 150 条 SQL
```

`extends BaseMapper` 之后，这 150 条是 **0 条**。省下来的时间用来写复杂 SQL，收益高得多。

### 2. 手写条件查询极易出 bug

```java
// ❌ 手写拼接
String sql = "select * from user where 1=1 "
        + (name != null ? "and username like '%" + name + "%'" : "");

// ✅ Wrapper
QueryWrapper<User> wrapper = new QueryWrapper<>();
wrapper.like(StringUtils.hasText(name), "username", name);
userMapper.selectList(wrapper);
```

前者不仅字符串拼接繁琐，还是 SQL 注入的温床。

### 3. 分页手写要自己算 offset

```sql
select * from user limit (page-1)*size, size
```

还得再查一次 `count(*)` 算总数。MP 的分页插件一行 `selectPage(page, null)` 就完了。

### 4. 记忆量并没有减少

不记注解名，就要记表结构、列名、JOIN 条件、驼峰转换规则。**记忆量没少，只是从「API」换成了「数据库 schema」**。而且 schema 会变，注解不会。

## 为什么框架也不是万能

### 1. @Many 会造成 N+1 查询（最致命）

```java
@Result(column = "id", property = "orders",
        many = @Many(select = "...OrderMapper.selectByUid"))
```

实际执行：

```sql
SELECT * FROM t_user;                  -- 1 次
SELECT * FROM t_order WHERE uid = 1;   -- 第 1 个用户的订单
SELECT * FROM t_order WHERE uid = 2;   -- 第 2 个用户的订单
...
```

1000 个用户 = **1001 次数据库往返**。真实项目这么写会被 DBA 追着骂。

**正确做法**：手写 JOIN，一条 SQL 解决。

```sql
SELECT u.*, o.id AS order_id, o.amount
FROM t_user u LEFT JOIN t_order o ON o.uid = u.id
```

### 2. 复杂 SQL 只有手写才能优化到位

执行计划、索引命中、子查询、窗口函数——ORM 生成的 SQL 你控制不了。复杂业务必须手写。

### 3. @Results 繁琐且 ROI 低

字段名对得上就不用写；列名和属性名不一致时才需要。而多表查询真正该做的是 JOIN + VO，而不是一堆 `@Result`。

## 手写 SQL 的三条红线

### 1. 用 `#{}`，不要用 `${}`

```java
@Select("select * from user where username = #{name}")    // ✅ 预编译，防注入
@Select("select * from user where username = '${name}'")  // ❌ 字符串拼接，SQL 注入
```

### 2. SQL 放在 Mapper / XML，不要写在 Controller

```
Controller（收请求）
   ↓
Service（业务逻辑）
   ↓
Mapper（SQL 在这里）
```

SQL 散落在 Controller 里，改一处要翻十个文件。

### 3. 超过 10 行的 SQL 挪到 XML

注解里的字符串没有语法高亮、不能格式化、不能复用 `<sql>` 片段、不好做条件拼接。长 SQL 放 XML 才是正路。

## 怎么快速判断

问自己三个问题：

1. **只涉及一张表吗？** → 是：用 `BaseMapper` / `Wrapper`
2. **需要多表关联吗？** → 是：手写 SQL（JOIN）
3. **返回结构和实体不一样吗？** → 是：要么 VO + `@Results`，要么直接 `select` 别名映射

## 一句话

> **框架负责"别让你写重复代码"，SQL 负责"别让数据库干蠢事"。**
> 单表交给框架，多表交给你自己。

## 相关

- [[第6集-多表查询与字段映射]]
- [[MyBatis多表查询与字段映射]]
- [[MyBatis-Plus入门]]
- [[数据源与连接池]]