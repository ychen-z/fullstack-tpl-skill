# 📚 练习考题 02 — 在线课程学习平台（中级）

> **预计用时**：5 ~ 6 小时  
> **难度**：⭐⭐⭐⭐☆  
> **核心考点**：C端 + B端双端、多角色权限、N+1 查询优化、Redis 缓存、学习进度追踪

---

## 一、项目背景

某在线教育机构需要一套课程学习平台。学员在**前台**自主浏览、免费加入课程并追踪学习进度；讲师和管理员在**后台**发布课程、管理内容和查看数据。

---

## 二、角色说明

| 角色 | 端 | 说明 |
|------|----|------|
| **游客** | 前台 | 可浏览课程列表和简介，不可查看章节内容 |
| **学员（Student）** | 前台 | 注册登录后可加入课程、学习章节、提交评价 |
| **讲师（Instructor）** | 后台 | 管理自己发布的课程和章节内容，查看本课程学员数据 |
| **管理员（Admin）** | 后台 | 管理所有课程、所有用户、查看全局统计 |

---

## 三、功能需求

### 3.1 用户前台

**课程列表页（首页）**

- 展示课程卡片：封面占位图、课程名、讲师名、分类标签、章节数、学员人数、难度（入门 / 中级 / 高级）
- 支持按分类筛选、难度筛选、关键词搜索（课程名 + 讲师名模糊匹配）
- 排序：默认按最新发布；可切换「最多学员」、「最高评分」
- 分页展示，每页 12 条

**课程详情页**

- 课程基本信息：名称、描述、讲师简介、分类、难度、更新时间、学员总数、评分（平均）
- 章节目录：展示所有章节标题；未加入课程时内容区显示锁定状态
- 已加入课程时展示每个章节的完成状态（未学 / 学习中 / 已完成）
- 评价列表：展示学员评分和文字评价（分页，每页 5 条）
- 底部「加入课程」按钮：已加入则变为「继续学习」跳转到上次进度

**章节学习页（需已加入课程）**

- 展示章节标题、内容（文本 + 可选视频链接）
- 左侧章节目录导航（高亮当前章节、标注已完成）
- 点击「标记完成」将该章节状态更新为 completed
- 章节全部完成后，课程状态自动变为 completed

**个人中心（需登录）**

- 我的课程列表：课程名、加入时间、学习进度（已完成章节 / 总章节数）、状态
- 快速跳转到对应课程的学习页

**用户认证**

- 邮箱 + 密码注册，默认角色 Student
- 登录返回 JWT Token
- **登出时 Token 加入 Redis 黑名单**，有效期内不可复用

---

### 3.2 管理后台

**课程管理（Admin + Instructor）**

- 课程列表：名称、讲师、分类、状态（草稿 / 已发布 / 已下线）、学员数、评分、创建时间
- 新增课程：名称、分类、难度、封面、描述、讲师（Admin 可指定，Instructor 默认自己）
- 编辑课程：有学员加入的已发布课程不可删除
- 课程状态流转：草稿 → 发布 → 下线
- 章节管理：在课程下 CRUD 章节（标题、内容、视频 URL、排序号）

**学员管理（Admin 专属）**

- 用户列表：姓名、邮箱、角色、注册时间、加入课程数
- 禁用 / 启用账号（禁用后 Token 立即失效，使用 Redis 实现）
- 将用户角色升级为 Instructor

**统计看板（Dashboard）**

> ⚠️ **性能要求**：统计摘要数据使用 Redis 缓存，TTL = 5 分钟

- 总学员数 / 总课程数 / 本周新增注册数 / 本周新增加入课程数
- 课程完成率排行（Top 5，完成人数 / 学员总数）
- 近 7 天每日新增学员趋势（折线图）

---

## 四、技术要求

### 后端

- RESTful API，路由前缀 `/api/v1/`
- **关联查询必须使用 Eager Loading**：课程列表需返回讲师名、章节数、平均评分，禁止 N+1
- Redis 使用：Token 黑名单 + 账号禁用即时失效 + Dashboard 统计缓存
- 角色权限中间件：Admin > Instructor > Student，越权返回 403
- 统一返回格式：`{ code, message, data, pagination? }`

### 前端

- **双端路由分离**：前台 `/`，后台 `/admin`，独立布局和登录页
- 前台：游客可访问课程列表和详情；登录后才可加入、学习、评价
- 后台：整体鉴权 + 角色菜单控制（Instructor 看不到学员管理入口）
- 学习进度在前台有视觉呈现（进度条 / 章节完成图标）
- 全局 Loading、空状态、Toast 通知统一处理

---

## 五、数据模型参考

```
User（用户）
  - id, name, email, password_hash
  - role (admin / instructor / student)
  - bio, avatar_url, is_active
  - created_at, updated_at

Category（课程分类）
  - id, name, sort_order

Course（课程）
  - id, title, description, cover_url
  - category_id → Category, instructor_id → User
  - level (beginner / intermediate / advanced)
  - status (draft / published / offline)
  - student_count, avg_rating
  - created_at, updated_at

Chapter（章节）
  - id, course_id → Course, title, content, video_url
  - sort_order, created_at, updated_at

Enrollment（学员加入课程）
  - id, course_id → Course, user_id → User
  - status (in_progress / completed)
  - enrolled_at, completed_at

ChapterProgress（章节学习进度）
  - id, enrollment_id → Enrollment, chapter_id → Chapter
  - status (not_started / completed)
  - completed_at

Review（课程评价）
  - id, course_id → Course, user_id → User
  - rating (1~5), content, created_at
```

---

## 六、加分项（收尾阶段完成）

| 项目 | 说明 | 分值参考 |
|------|------|---------|
| Docker Compose | 含后端、前端、MySQL、Redis 四个服务 | +10 |
| Swagger 文档 | 覆盖所有 API，标注角色权限 | +10 |
| 后端单元测试 | 覆盖学习进度更新逻辑 + 权限校验 | +10 |

---

## 七、验收标准

- [ ] 游客可浏览课程列表和详情，未登录时章节内容显示锁定
- [ ] 加入课程后，章节完成状态正确更新，全部完成时课程自动标记 completed
- [ ] 登出后原 Token 不可复用（Redis 黑名单生效）
- [ ] 禁用用户后，该用户现有 Token 立即失效
- [ ] 前后台路由鉴权完全隔离，角色菜单控制正确
- [ ] 课程列表接口无 N+1（含讲师名、章节数一次查询返回）
- [ ] Dashboard 统计数据有 Redis 缓存（连续请求响应加速）
- [ ] Instructor 无法访问学员管理页面（403 或菜单不可见）
