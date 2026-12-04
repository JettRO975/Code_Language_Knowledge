---
tags:
  - SpringBoot
  - 原理
  - RESTful
---

# RESTful架构

> 概念课笔记，对应视频 **P5**（[[第4集-RESTful与Swagger]]），没有对应代码。

## 一句话理解

**用 URL 表示「资源」，用 HTTP 方法表示「动作」。**

同一份资源只有**一个** URL，靠 HTTP 方法来区分你要干什么。

## 传统写法 vs REST 写法

| 需求 | 传统（动词式） | RESTful |
| --- | --- | --- |
| 查用户 | `GET /getUser?id=1` | `GET /users/1` |
| 查全部用户 | `GET /getAllUsers` | `GET /users` |
| 新增用户 | `POST /addUser` | `POST /users` |
| 修改用户 | `POST /updateUser` | `PUT /users/1` |
| 删除用户 | `POST /deleteUser?id=1` | `DELETE /users/1` |

传统写法把**动作写在 URL 里**；RESTful 把动作交给 HTTP 方法，URL 只描述**资源**（`users` 是资源，`1` 是哪个用户）。

## HTTP 方法与动作的对应

| 方法 | 语义 | 是否幂等 | 例子 |
| --- | --- | --- | --- |
| `GET` | 查询 | 是 | `GET /users/1` |
| `POST` | 新增 | 否 | `POST /users` |
| `PUT` | **全量**更新 | 是 | `PUT /users/1` |
| `PATCH` | **部分**更新 | 否 | `PATCH /users/1` |
| `DELETE` | 删除 | 是 | `DELETE /users/1` |

**幂等**：调一次和调十次，结果一样。GET/PUT/DELETE 幂等，POST/PATCH 不幂等。

## 状态码也要用对

RESTful 强调「用 HTTP 自带的语义表达结果」，不要所有接口都返回 200：

| 场景 | 状态码 |
| --- | --- |
| 查询成功 | 200 |
| 新增成功 | 201 Created |
| 删除成功且无返回体 | 204 No Content |
| 参数不对 | 400 |
| 没登录 | 401 |
| 没权限 | 403 |
| 资源不存在 | 404 |
| 服务端出错 | 500 |

详见 [[HTTP状态码]]。

## 其他几条原则

1. **无状态**：服务端不保存客户端会话，每个请求自带认证信息（对应后面的 JWT 认证）
2. **统一接口**：资源用名词复数（`users` 而不是 `user`）
3. **可缓存**：GET 请求应当可以被缓存
4. **分层**：客户端不关心服务端内部结构

## 在 Spring Boot 里怎么落地

| 需求 | 写法 |
| --- | --- |
| 路径参数 `/users/{id}` | `@PathVariable` |
| 请求体 JSON | `@RequestBody` |
| 查询参数 `?page=1` | `@RequestParam` |
| 指定方法 | `@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping` |
| 返回状态码 | `@ResponseStatus` 或 `ResponseEntity` |

示例：

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/{id}")
    public User get(@PathVariable Long id) { ... }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) { ... }

    @PutMapping("/{id}")
    public User update(@PathVariable Long id, @RequestBody User user) { ... }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) { ... }
}
```

> `@PathVariable` 和 `@RequestBody` 我还没实际写过，等写代码时再补细节。

## 常见误区

1. **URL 里写动词**：`/deleteUser` 不是 RESTful，应该用 `DELETE /users/1`
2. **全部用 POST**：RESTful 要求用对 HTTP 方法
3. **全部返回 200**：即使出错了也返回 200 再在 body 里写 code，那是「伪 REST」
4. **单数资源名**：`/user/1` 不如 `/users/1` 常见

### query 参数不是敌人

第 5 个要单独说：**不要以为 RESTful 就不能用问号**。问号完全合法，关键看用途。

| 场景 | 正确写法 | 错误写法 |
| --- | --- | --- |
| 标识某一个具体资源 | `GET /users/1` | `GET /users?id=1` |
| 筛选 / 分页 / 排序 | `GET /users?role=admin&page=2` | — |

**分界线**：

- 路径参数 → 「要哪一个」
- query 参数 → 「怎么筛、怎么排、第几页」

## 相关

- [[第4集-RESTful与Swagger]]
- [[HTTP状态码]]
- [[接口文档Swagger]]
- [[注解与组件扫描]]
- [[参数绑定机制]]