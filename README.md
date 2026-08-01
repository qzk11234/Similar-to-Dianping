# 🍽️ Similar-to-Dianping（仿大众点评）

基于 Spring Boot 2.7 + Redis 的高并发点评平台，核心亮点是**秒杀优惠券**模块，通过 Lua 脚本 + 阻塞队列异步持久化实现高并发下的库存安全扣减。

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.18-brightgreen)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-17-orange)](https://openjdk.org/projects/jdk/17/)
[![MySQL](https://img.shields.io/badge/MySQL-5.x-blue)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-6.x-red)](https://redis.io/)

---

## 📋 功能模块

| 模块 | 功能 | 技术亮点 |
|------|------|----------|
| 👤 用户模块 | 登录/注册、短信验证码、Token 刷新 | 基于 Redis 的 Session 共享 + 双拦截器 |
| 🏪 商户模块 | 商户列表、详情、类型筛选、附近推荐 | Geo 地理位置搜索 |
| 📝 探店笔记 | 发布笔记、点赞、评论、滚动分页 | Feed 流推送到粉丝收件箱 |
| 👥 社交模块 | 关注/取关、共同关注 | Set 交集运算 |
| 💰 秒杀优惠券 | **核心功能**：高并发秒杀下单 | **Lua 原子脚本 + 阻塞队列异步写库** |

---

## 🚀 秒杀架构（核心）

```
用户请求 POST /voucher-order/seckill/{id}
         │
         ▼
┌─────────────────────────────────┐
│  1. Redis Lua 脚本（原子执行）    │
│  ┌───────────────────────────┐  │
│  │ a. 检查库存 > 0            │  │
│  │ b. 检查用户未重复下单       │  │
│  │ c. 扣减库存 (incrby -1)   │  │
│  │ d. 记录用户 (sadd)        │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
         │ result = 0 (成功)
         ▼
┌─────────────────────────────────┐
│  2. 订单放入 BlockingQueue       │  ← 快速返回，不阻塞请求
└─────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────┐
│  3. 单线程异步消费者             │
│  ┌───────────────────────────┐  │
│  │ a. Redisson 分布式锁防重   │  │
│  │ b. 扣减 MySQL 库存         │  │
│  │ c. 写入订单到 MySQL        │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

### 为什么这样设计？

- **Lua 脚本**在 Redis 中原子执行，避免了并发下的超卖和重复下单问题
- **阻塞队列**让请求快速返回，数据库写入异步化，削峰填谷
- **Redisson 分布式锁**保证了数据库写入时的一人一单安全

---

## 🛠️ 技术栈

| 层级 | 技术 |
|------|------|
| 后端框架 | Spring Boot 2.7.18 |
| ORM | MyBatis-Plus 3.5.5 |
| 缓存/NoSQL | Redis（Lettuce 连接池） |
| 分布式锁 | Redisson 3.13.6 |
| 数据库 | MySQL 5.x |
| 工具库 | Hutool 5.7、Lombok |
| AOP | AspectJ Weaver（暴露代理对象） |

---

## 📦 快速启动

### 环境要求

- JDK 17+
- MySQL 5.x / 8.x
- Redis 6.x+

### 1. 初始化数据库

```bash
# 创建数据库并导入初始化脚本
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS hmdp DEFAULT CHARSET utf8mb4;"
mysql -u root -p hmdp < src/main/resources/db/similar-to-dianping.sql
```

### 2. 修改配置

编辑 `src/main/resources/application.yaml`，修改 MySQL 和 Redis 连接信息：

```yaml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/hmdp?useSSL=false&serverTimezone=UTC
    username: root
    password: 你的密码
  redis:
    host: 127.0.0.1
    port: 6379
    password:  # 如果有密码，填写在这里
```

### 3. 启动

```bash
mvn spring-boot:run
```

启动后访问：`http://localhost:8081`

---

## 📡 API 接口

### 秒杀优惠券

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/voucher-order/seckill/{id}` | 秒杀下单（需登录） |

### 商户

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/shop/{id}` | 查询商户详情（含缓存） |
| GET | `/shop/type-list` | 商户类型列表 |
| GET | `/shop/of/type?typeId={id}` | 按类型查询商户 |

### 用户

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/user/code` | 发送短信验证码 |
| POST | `/user/login` | 登录 |
| GET | `/user/me` | 获取当前用户信息 |

### 探店笔记

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/blog/hot?current={page}` | 热门笔记 |
| GET | `/blog/of/user?userId={id}` | 用户笔记 |
| GET | `/blog/of/follow?lastId={id}&offset={n}` | 关注用户笔记（滚动分页） |

---

## 📁 项目结构

```
src/main/java/com/similar/dianping/
├── config/          # Spring 配置（MVC、MyBatis、Redisson）
├── controller/      # REST 控制器
├── dto/             # 数据传输对象
├── entity/          # 数据库实体
├── mapper/          # MyBatis Mapper 接口
├── service/         # 业务接口
│   └── impl/        # 业务实现
└── utils/           # 工具类（Redis ID 生成器、拦截器、分布式锁）

src/main/resources/
├── application.yaml # 配置文件
├── db/              # 数据库初始化 SQL
└── seckill.lua      # 秒杀 Lua 脚本（Redis 执行）
```

---

## 📄 License

仅供学习参考使用。
