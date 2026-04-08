# � 练习考题 03 — 社区问答平台（进阶级）

> **预计用时**：5 ~ 6 小时  
> **难度**：⭐⭐⭐⭐⭐  
> **核心考点**：C端 + B端双端、UGC 内容管理、Redis 点赞计数 + 热帖排行、N+1 深度优化、举报审核工作流

---

## 一、项目背景

某技术社区需要一套问答平台，用户在**前台**发帖提问、回答、点赞、评论、关注他人；运营团队在**后台**审核举报内容、管理用户、查看运营数据。

---

## 二、角色说明

| 角色 | 端 | 说明 |
|------|----|------|
| **游客** | 前台 | 可浏览帖子列表和详情，不可互动 |
| **普通用户** | 前台 | 注册登录后可发帖、回答、点赞、评论、举报、关注 |
| **版主（Moderator）** | 前台 + 后台 | 前台正常使用；后台可审核举报、删除违规内容 |
| **管理员（Admin）** | 后台 | 管理所有用户、内容、标签、查看全局数据 |

---

## 三、功能需求

### 3.1 用户前台

**首页（帖子列表）**

- 帖子卡片：标题、作者头像 + 昵称、标签、点赞数、回答数、浏览数、发布时间
- 支持按标签筛选、关键词搜索（标题 + 内容模糊匹配）
- 排序切换：「最新发布」/ 「最多点赞」/ 「最热（综合热度）」
- 分页展示，每页 15 条
- **侧边栏**：热门标签 Top 10、本周热帖 Top 5（使用 Redis Sorted Set 实时维护）

**帖子详情页**

- 帖子完整内容（Markdown 渲染）、作者信息、发布时间、标签
- 点赞按钮（已赞高亮，点赞数实时显示）；**点赞计数使用 Redis 存储，定期同步到数据库**
- 浏览数每次访问 +1（Redis incr，不需精确同步）
- 回答列表：按点赞数降序；每条回答可独立点赞、评论
- 评论区：支持二级评论（评论 + 回复评论，最多两层）
- 举报按钮：举报帖子或回答，填写举报原因

**发帖 / 编辑帖子（需登录）**

- 标题（必填）、内容（Markdown 文本域）、选择标签（多选，最多 5 个）
- 草稿保存：内容自动保存到 LocalStorage（前端实现）

**用户个人主页**

- 展示用户信息：头像、昵称、简介、注册时间、发帖数、获赞总数、关注者数 / 关注中数
- 该用户发布的帖子列表（分页）
- 关注 / 取关按钮（已登录用户可操作）

**关注系统（需登录）**

- 关注 / 取关某用户
- 「我的关注」Tab：关注用户的最新帖子 Feed 流（按时间倒序）

**个人设置（需登录）**

- 修改昵称、头像 URL、个人简介
- 修改密码（需验证旧密码）

**用户认证**

- 邮箱 + 密码注册（校验邮箱唯一性）
- 登录返回 JWT Token
- **登出时 Token 加入 Redis 黑名单**

---

### 3.2 管理后台

**举报审核（Admin + Moderator）**

- 举报列表：被举报内容摘要、举报人、举报原因、举报时间、状态（待处理 / 已处理）
- 审核操作：
  - 「忽略」：标记举报为无效，内容保留
  - 「删除内容」：删除被举报帖子或回答，同时通知（记录）内容作者
  - 「封禁用户」：封禁违规用户账号（Token 立即失效）

**用户管理（Admin 专属）**

- 用户列表：昵称、邮箱、角色、注册时间、发帖数、是否封禁
- 封禁 / 解封账号（封禁后 Token 立即失效，使用 Redis 实现）
- 升级为 Moderator / 降级为普通用户

**标签管理（Admin 专属）**

- 标签 CRUD：标签名（唯一）、描述、颜色、使用帖子数
- 合并标签：将废弃标签的帖子全部迁移到目标标签

**内容概览（Dashboard）**

> ⚠️ **性能要求**：统计数据使用 Redis 缓存，TTL = 10 分钟

- 总用户数 / 总帖子数 / 今日新增帖子 / 待处理举报数
- 近 7 天每日新增帖子 + 注册用户趋势（双折线图）
- 今日热门标签 Top 10（按使用次数）
- 本周热帖 Top 5（含标题、点赞数、回答数）

---

## 四、技术要求

### 后端

- RESTful API，路由前缀 `/api/v1/`
- **严格 Eager Loading**：
  - 帖子列表需返回作者信息、标签列表、点赞数、回答数，禁止 N+1
  - 回答列表需返回作者信息，禁止 N+1
- **Redis 使用（必须实现以下三处）**：
  1. 点赞计数（`post:likes:{id}`），用户点赞状态（`user:liked_posts:{uid}`）
  2. 帖子浏览数（`post:views:{id}`，Redis incr）
  3. 本周热帖排行（`hot:posts:week`，Sorted Set，按综合热度分）
- Token 黑名单 + 账号封禁即时失效
- 统一返回格式：`{ code, message, data, pagination? }`

### 前端

- **双端路由分离**：前台 `/`，后台 `/admin`，独立布局和登录
- 前台游客可访问列表和详情；登录后才可互动
- Markdown 渲染（可用 `marked` / `markdown-it` 等库）
- 点赞操作需有乐观更新（先更新 UI，请求失败后回滚）
- 后台角色菜单控制（Moderator 只见举报审核，Admin 见全部）

---

## 五、数据模型参考

```
User（用户）
  - id, nickname, email, password_hash, avatar_url, bio
  - role (admin / moderator / user)
  - post_count, total_likes_received
  - is_banned, created_at, updated_at

Tag（标签）
  - id, name (唯一), description, color, post_count
  - created_at

Post（帖子）
  - id, title, content (Markdown), author_id → User
  - status (published / deleted)
  - like_count, view_count, answer_count
  - created_at, updated_at

PostTag（帖子标签关联）
  - post_id → Post, tag_id → Tag

Answer（回答）
  - id, post_id → Post, author_id → User, content
  - like_count, status (published / deleted)
  - created_at, updated_at

Comment（评论，支持二级）
  - id, answer_id → Answer, author_id → User, content
  - parent_id → Comment (null 为一级评论)
  - created_at

Like（点赞记录，用于持久化）
  - id, user_id → User, target_type (post/answer), target_id
  - created_at

Follow（关注关系）
  - follower_id → User, following_id → User
  - created_at

Report（举报）
  - id, reporter_id → User
  - target_type (post/answer), target_id
  - reason, status (pending / resolved_ignore / resolved_delete)
  - handled_by → User, handled_at, created_at
```

---

## 六、加分项（收尾阶段完成）

| 项目 | 说明 | 分值参考 |
|------|------|---------|
| Docker Compose | 含后端、前端、MySQL、Redis 四个服务 | +10 |
| Swagger 文档 | 覆盖所有 API | +10 |
| 后端单元测试 | 覆盖点赞逻辑（Redis 写入 + 去重）+ 举报审核流转 | +10 |

---

## 七、验收标准

- [ ] 游客可浏览帖子列表和详情，未登录时点赞 / 回答按钮引导去登录
- [ ] 点赞操作幂等（同一用户对同一帖子只能点赞一次，再次点击取消）
- [ ] 点赞数在 Redis 中实时更新，刷新页面数据正确
- [ ] 本周热帖侧边栏在发帖 / 点赞后数据有变化（Sorted Set 生效）
- [ ] 帖子列表接口无 N+1（含作者信息 + 标签一次返回）
- [ ] 封禁用户后 Token 立即失效（Redis 黑名单）
- [ ] 举报审核流转正确：删除内容后帖子 status 变为 deleted，前台不再展示
- [ ] 关注 Feed 流：只展示已关注用户的帖子，按时间倒序
- [ ] 前后台路由鉴权隔离，角色菜单控制准确