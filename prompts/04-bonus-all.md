# 加分项一键冲刺 Prompt

> **使用时机**：版本 B 验收通过 + 考题完整度自查完成后，剩余时间 ≥ 20 分钟时使用
> **目的**：一次性触发 Docker + Swagger + 单元测试三项加分项，按顺序完成，最大化得分
> **使用方式**：全文复制发送，无需修改

---

## Prompt 内容

```
请帮我按顺序完成以下三项加分项，每完成一项暂停并告诉我执行 git commit 命令，我确认后回复"继续"，你再进行下一项。

---

## 第一项：Docker 部署支持 (+5 分)

阅读当前项目的目录结构和代码，为项目添加 Docker 部署支持，要求：

1. 根据实际技术栈生成合适的 Dockerfile
   - 后端 Dockerfile（放在 `backend/Dockerfile`）
   - 前端 Dockerfile（放在 `frontend/Dockerfile`，使用 nginx）

2. 生成 `docker-compose.yml`（放在项目根目录），包含：
   - 数据库服务（根据项目实际使用的数据库：sqlite/postgres/mysql）
   - 后端服务（依赖数据库健康检查后才启动）
   - 前端服务（nginx 配置反向代理，将 `/api` 请求转发到后端）
   - 所有服务使用 volume 持久化数据
   - 环境变量从 .env 文件读取

3. 在 README.md 中追加"Docker 部署"章节，包含：
   - 启动命令：`docker-compose up -d --build`
   - 访问地址：`http://localhost:端口`
   - 停止命令：`docker-compose down`
   - 数据持久化说明

4. 确保 docker-compose 启动后，访问前端可以正常使用（包括登录、API 调用）

完成后告诉我执行：
```

git add .
git commit -m "feat: 添加 Docker 部署支持"

```

**然后等我回复"继续"再进行下一项。**

---

## 第二项：Swagger API 文档 (+3 分)

为后端 API 添加 Swagger/OpenAPI 文档支持，要求：

1. 根据当前后端框架安装并配置 Swagger：
   - Flask → 使用 `flask-restx` 或 `flasgger`
   - FastAPI → 内置支持，配置 OpenAPI metadata
   - Express → 使用 `swagger-jsdoc` + `swagger-ui-express`

2. 为所有现有 API 接口添加文档注释/装饰器，包含：
   - 接口描述
   - 请求参数（query/body/path）
   - 响应格式和状态码
   - 是否需要认证（🔒 标识）

3. 配置 Swagger UI 访问路径：
   - Flask/FastAPI: `/api/docs` 或 `/docs`
   - Express: `/api-docs`

4. 在 README.md 中追加"API 文档"章节，包含：
   - Swagger UI 访问地址
   - 说明认证接口需要先登录获取 token（如适用）

完成后告诉我执行：
```

git add .
git commit -m "feat: 添加 Swagger API 文档"

```

**然后等我回复"继续"再进行下一项。**

---

## 第三项：后端单元测试 (+5 分)

为项目添加后端单元测试，要求：

1. 根据当前后端框架选择测试方案：
   - Flask → 使用 `pytest` + `pytest-flask`
   - FastAPI → 使用 `pytest` + `httpx`
   - Express → 使用 `jest` + `supertest`

2. 在依赖文件中追加测试相关依赖（requirements.txt / package.json）

3. 创建测试配置和必要的 fixtures：
   - 测试配置文件（使用内存数据库或 mock）
   - 测试用初始数据（至少包含一个测试用户）
   - 测试必须独立运行，不依赖真实数据库服务

4. 编写不少于 8 个测试用例，覆盖：
   - 登录成功（正确账号密码，返回 token）
   - 登录失败（错误密码，返回 401）
   - 登录缺少参数（返回 400）
   - 未登录访问受保护接口（返回 401）
   - 已登录访问列表接口（返回 200 + 数据）
   - 已登录创建资源（返回 201 + 新资源）
   - 已登录更新资源（返回 200）
   - 已登录删除资源（返回 204 或 200）

5. 在 README.md 中追加"测试"章节，包含：
   - 运行测试命令（如：`pytest` / `npm test`）
   - 测试说明（使用内存数据库，不影响真实数据）

完成后告诉我执行：
```

git add .
git commit -m "test: 添加后端单元测试"

```

---

## 执行约束

- 每完成一项就暂停，等我 commit 后回复"继续"
- 如果某一项遇到技术问题无法实现，告诉我原因，我决定是跳过还是调整方案
- 如果我说"时间到，停止"，立刻停止，不要继续下一项
- 所有代码必须完整可运行，不要有 TODO 或占位符

现在开始第一项：Docker 部署支持。
```

---

## 使用说明

### 完整执行流程

```
你：[粘贴上面完整 Prompt]
  ↓
AI：完成 Docker → 输出 commit 命令
  ↓
你：git add . && git commit -m "feat: 添加 Docker 部署支持"
你：继续
  ↓
AI：完成 Swagger → 输出 commit 命令
  ↓
你：git add . && git commit -m "feat: 添加 Swagger API 文档"
你：继续
  ↓
AI：完成单元测试 → 输出 commit 命令
  ↓
你：git add . && git commit -m "test: 添加后端单元测试"
  ↓
完成！进入 STEP 7 收尾
```

### 时间不够时的止损策略

| 剩余时间   | 建议操作                          |
| ---------- | --------------------------------- |
| ≥ 30 分钟  | 三项全做                          |
| 20-30 分钟 | 做 Docker + Swagger，跳过单元测试 |
| 10-20 分钟 | 只做 Docker                       |
| < 10 分钟  | 不做加分项，直接进 STEP 7 收尾    |

**随时可喊停**：只要你说"时间到，停止"，AI 会立刻停止，已经 commit 的加分项得分不会丢失。

### 单独补做某一项

如果只想做其中某一项，直接使用对应的单独 Prompt：

- Docker → `prompts/02-devops.md`
- 单元测试 → `prompts/03-testing.md`
- Swagger → 从本文件中提取"第二项"部分单独发送

---

## 得分价值分析

```
Docker 部署      → +5 分（工程规范 20%，可测试性 20%）
Swagger 文档     → +3 分（工程规范 15%）
单元测试         → +5 分（可测试性 25%）
─────────────────────────────────────────────
总计             → +13 分（占总分 40% 左右）
```

这三项加分项直接影响"工程规范"和"可测试性"两个评分维度，**性价比极高**，时间允许的情况下务必完成。
