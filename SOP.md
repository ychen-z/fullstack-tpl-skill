# 考试当天 SOP

> 考试当天打开此文件，按步骤执行

---

## ⏰ 时间线

```
00:00 - 00:05   STEP 1  准备（初始化项目）
00:05 - 00:15   STEP 2  规划（AI 输出 DEVELOPMENT_PLAN.md）
00:15 - 01:05   STEP 3  版本 A（工程骨架 + 认证）
01:05 - 03:00   STEP 4  版本 B/C/D...（核心业务）
03:00 - 03:10   STEP 5  完整度自查
03:10 - 03:45   STEP 6  加分项冲刺
03:45 - 04:00   STEP 7  收尾
```

**核心原则：能跑起来 > 功能多 > 无 Bug**

---

## STEP 1｜准备（5 分钟）

```bash
mkdir exam-project && cd exam-project
git init
git commit --allow-empty -m "chore: init project"
cp /path/to/exam-template/AGENT.md ./AGENT.md
```

---

## STEP 2｜规划（10 分钟）

1. 打开 `prompts/01-kickoff-clear.md`，填入考题，发送给 AI
2. AI 输出 `DEVELOPMENT_PLAN.md`（数据库、API、版本拆分）
3. 检查规划合理后回复：`规划确认，切换 OpenSpec 模式，开始版本 A`
4. 将 `DEVELOPMENT_PLAN.md` 保存到项目根目录

---

## STEP 3｜版本 A（50 分钟）

**启动：**

```
/opsx:ff
基于 DEVELOPMENT_PLAN.md 中版本A的范围，生成 tasks 并开始执行。
```

**执行：**

```
/opsx:apply
```

**验收：**

```bash
cd backend && python main.py   # 终端1
cd frontend && npm run dev     # 终端2
# 访问 http://localhost:5173
```

- [ ] 页面正常打开
- [ ] 默认账号可登录（<admin@test.com> / 123456）
- [ ] 登录后看到首页，登出跳回登录页

**提交：**

```bash
git add . && git commit -m "feat: 完成版本A（工程骨架 + 认证 + 首页）"
```

---

## STEP 4｜版本 B/C/D 迭代（约 2 小时）

**循环执行直到 03:00：**

```
/opsx:ff
基于 DEVELOPMENT_PLAN.md 中版本[X]的范围，生成 tasks 并开始执行。
```

```
/opsx:apply
```

**每个版本完成后：**

1. 本地验证新功能
2. `git add . && git commit -m "feat: 完成版本X（具体功能）"`

**时间管控：**

- 剩余 > 40 分钟 → 继续下一版本
- 剩余 < 40 分钟 → 进入 STEP 5

---

## STEP 5｜完整度自查（10 分钟）

打开 `prompts/03-final-check.md`，填入考题，发送给 AI

**根据报告决策：**

- 有核心功能未完成 + 剩余 > 30 分钟 → 让 AI 补完
- 功能基本完成 → 进入 STEP 6

---

## STEP 6｜加分项冲刺（35 分钟）

打开 `prompts/04-bonus-all.md`，全文发送

```
Docker  → commit → 回复"继续" → (+5分)
Swagger → commit → 回复"继续" → (+3分)
单测    → commit              → (+5分)
```

**时间不够就停，已 commit 的得分不丢**

---

## STEP 7｜收尾（15 分钟）

**完善 README：**

```
请帮我生成完整的 README.md，包含：运行步骤、默认账号、API 文档
```

**最终检查：**

- [ ] .env.example 存在
- [ ] README 完整
- [ ] git 有多次提交

**最终提交：**

```bash
git add . && git commit -m "docs: 完善 README"
```

---

## 🚨 应急速查

| 情况           | 操作                                     |
| -------------- | ---------------------------------------- |
| 遇到报错       | `prompts/02-debug-checklist.md` 排错模板 |
| 时间 < 30 分钟 | 停止新功能，直接 STEP 7                  |
| AI 代码不完整  | "请给出 [文件] 的完整内容"               |
| AI 改坏功能    | "请恢复到之前可运行的状态"               |

---

## � 文件速查

```
prompts/
├── 01-kickoff-clear.md   ← STEP 2 开场
├── 02-debug-checklist.md ← 排错 / 验收
├── 03-final-check.md     ← STEP 5 自查
└── 04-bonus-all.md       ← STEP 6 加分项
```
