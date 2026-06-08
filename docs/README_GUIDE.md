# Project README Guide Template

> 用途：用于编写通用项目的 README 或交付说明，帮助团队成员快速理解项目目标、结构、启动方式、开发流程、测试方式和发布入口。本文档不绑定具体业务或技术栈。

## 1. 项目概览

| 字段 | 内容 |
| --- | --- |
| 项目名称 | 待填写 |
| 项目类型 | Web App / SaaS / AI 工具 / 小程序 / 自动化服务 / 内容工具 / 后台管理系统 / 移动端应用 / API 服务 / 其他 |
| 当前状态 | 草稿 / 开发中 / 测试中 / 已发布 / 维护中 |
| 负责人 | 待填写 |
| 最近更新 | 待填写 |

## 2. 项目目标

- 待填写：项目解决什么问题。
- 待填写：项目服务哪些用户或协作角色。
- 待填写：项目当前阶段的主要目标。

## 3. 功能概览

| 功能 / 模块 | 状态 | 说明 | 相关文档 |
| --- | --- | --- | --- |
| 待填写 | 规划中 / 开发中 / 已完成 / 已废弃 | 待填写 | 待填写 |

## 4. 仓库结构

```text
待填写：列出当前仓库主要目录和文件用途。
```

| 路径 | 用途 |
| --- | --- |
| docs/ | 项目文档模板或项目文档 |
| src/ | 如项目包含源码，可填写源码目录说明 |
| tests/ | 如项目包含测试，可填写测试目录说明 |
| scripts/ | 如项目包含脚本，可填写脚本目录说明 |
| .agents/ | Codex skill 和协作配置 |

## 5. 本地准备

> 如当前项目尚未确定技术栈，请保留为待填写，不要写入无法验证的命令。

| 项目 | 说明 |
| --- | --- |
| 运行环境 | 待填写 |
| 依赖安装 | 待填写 |
| 环境变量 | 待填写 |
| 本地数据 | 待填写 |
| 外部服务 | 待填写 |

## 6. 常用命令

| 操作 | 命令 | 说明 |
| --- | --- | --- |
| 安装依赖 | 待填写 | 如不适用可写 N/A |
| 启动开发环境 | 待填写 | 如不适用可写 N/A |
| 运行测试 | 待填写 | 如不适用可写 N/A |
| 静态检查 | 待填写 | 如不适用可写 N/A |
| 构建 | 待填写 | 如不适用可写 N/A |
| 发布 | 待填写 | 如不适用可写 N/A |

## 7. 环境变量

| 名称 | 用途 | 是否必填 | 是否敏感 | 示例 / 说明 |
| --- | --- | --- | --- | --- |
| 待填写 | 待填写 | 是 / 否 | 是 / 否 | 待填写 |

## 8. 开发流程

1. 阅读任务卡和相关文档。
2. 确认范围、验收标准、风险和回滚方式。
3. 基于现有结构进行最小必要变更。
4. 补充或更新测试、文档和验证说明。
5. 提交 PR 并等待审查。

## 9. 测试说明

| 测试类型 | 命令 / 方法 | 覆盖范围 | 备注 |
| --- | --- | --- | --- |
| 单元测试 | 待填写 | 待填写 | 待填写 |
| 集成测试 | 待填写 | 待填写 | 待填写 |
| 端到端测试 | 待填写 | 待填写 | 待填写 |
| 手动验证 | 待填写 | 待填写 | 待填写 |

## 10. 发布说明

- 待填写：发布入口、审批流程、发布窗口和回滚方式。
- 待填写：发布后验证和监控要求。

## 11. 文档索引

| 文档 | 用途 |
| --- | --- |
| docs/PRD.md | 产品需求和范围 |
| docs/ARCHITECTURE.md | 架构设计和模块边界 |
| docs/API.md | API、事件或服务契约 |
| docs/DESIGN.md | 页面、组件和交互设计 |
| docs/TEST_PLAN.md | 测试计划和验收门禁 |
| docs/SECURITY.md | 安全要求和检查清单 |
| docs/RELEASE.md | 发布、验证和回滚流程 |

## 12. 贡献与协作

- 待填写：分支命名、提交规范、PR 要求和审查流程。
- 待填写：任务拆分、文档更新和测试要求。

## 13. 常见问题

| 问题 | 解答 |
| --- | --- |
| 待填写 | 待填写 |

## 14. 验收标准 / 检查清单

- [ ] 项目目标、状态和负责人已说明。
- [ ] 仓库结构、环境准备和常用命令已说明或标记为 N/A。
- [ ] 测试、发布、文档索引和协作流程已说明。
- [ ] 环境变量和敏感配置不包含真实密钥。
- [ ] 文档不绑定具体业务、行业或技术栈。
---

## 15. Codex 标准项目流程

本节用于说明所有子项目在使用 Codex 时的标准执行顺序。

核心原则：

```text
一个 skill = 一个任务 = 一个 PR
一个 PR 合并后，再进入下一个 skill
每次任务必须明确“本次只允许修改”和“禁止修改”
```

不要一次让 Codex 完成整个项目。
不要把产品、架构、测试、安全、发布和代码实现混在同一个 PR 里。

---

## 16. 母仓库和子仓库使用方式

### 16.1 母仓库

母仓库用于保存通用模板和流程规则。

母仓库只维护：

* `AGENTS.md`
* `.agents/skills/*/SKILL.md`
* `docs/*`
* `TASK_TEMPLATE.md`
* `PR_TEMPLATE.md`
* `README.md`
* `docs/README_GUIDE.md`

母仓库不写业务代码，不绑定具体项目，不绑定具体技术栈。

### 16.2 子仓库

子仓库用于具体项目开发。

创建方式：

```text
codex-project-template
→ Use this template
→ Create a new repository
```

创建子仓库后，在 Codex 中选择该子仓库，然后按照本文件中的标准流程执行。

---

## 17. TASK_TEMPLATE.md 使用方式

`TASK_TEMPLATE.md` 用于开工前。

每次给 Codex 下任务前，都应该先明确：

* 任务目标
* 任务背景
* 本次范围
* 本次不做什么
* 输入文件
* 输出文件
* 验收标准
* 风险
* 回滚方式
* 使用哪个 skill

推荐任务格式：

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 <skill-name> skill。

目标：
<本次任务目标>

参考文件：
- <相关文档>

本次只允许修改：
- <允许修改的文件>

禁止修改：
- <禁止修改的文件>

如果发现需要修改禁止文件，请不要修改，只在回复里列为建议。

要求：
1. 不要安装依赖，除非任务明确允许。
2. 不要写无关业务代码。
3. 不要修改无关文件。
4. 不要扩大任务范围。
5. 完成后创建一个只包含允许文件的 PR。
```

---

## 18. PR_TEMPLATE.md 使用方式

`PR_TEMPLATE.md` 用于合并前。

每个 PR 合并前，都应检查：

* 变更内容是否清楚
* 是否只修改了允许文件
* 是否存在无关改动
* 测试结果是否充分
* 文档是否同步
* 是否存在安全风险
* 是否有回滚方式
* 是否可以合并

推荐审查提示词：

```text
请阅读 AGENTS.md、docs/README_GUIDE.md 和 PR_TEMPLATE.md。

使用 reviewer skill。

请基于 PR_TEMPLATE.md 的检查项审查当前 PR。

本次不允许修改任何文件。

请检查：
1. 变更内容是否清楚。
2. 是否只修改了允许范围内的文件。
3. 是否有无关改动。
4. 测试结果是否充分。
5. 文档是否同步。
6. 是否存在安全风险。
7. 是否有回滚方式。
8. 是否建议合并。

请输出：
通过 / 有条件通过 / 阻塞。
```

---

## 19. 第一阶段：文档规划阶段

第一阶段只写文档，不写业务代码。

目标是让项目在进入代码实现前，具备完整的：

* 产品需求
* 架构方案
* API 契约
* 测试计划
* 安全审查
* 发布规划
* 开发前审查结论

标准顺序：

```text
pm-scope
→ architecture-plan
→ qa-regression
→ architecture-plan 关闭 QA blocker
→ security-review
→ devops-release
→ reviewer
```

---

## 20. 步骤 1：pm-scope

目标：生成产品 PRD。

产出：

```text
docs/PRD.md
```

提示词：

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 pm-scope skill。

请基于当前 main 分支启动产品规划。

项目名称：
<项目名>

项目想法：
<项目想法>

参考文件：
- TASK_TEMPLATE.md
- docs/PRD.md

本次只允许修改：
- docs/PRD.md

禁止修改：
- docs/ARCHITECTURE.md
- docs/API.md
- docs/DESIGN.md
- docs/TEST_PLAN.md
- docs/SECURITY.md
- docs/RELEASE.md
- AGENTS.md
- .agents/skills
- 任何业务代码

如果发现需要修改禁止文件，请不要修改，只在回复里列为建议。

请完成：
1. 更新 docs/PRD.md
2. 明确产品定位
3. 明确目标用户
4. 明确 MVP 范围
5. 明确本期不做什么
6. 输出核心用户流程
7. 输出页面清单
8. 输出 API 需求
9. 输出数据需求
10. 输出权限需求
11. 输出验收标准
12. 拆分前端、后端、QA、安全、DevOps、Reviewer 的任务

要求：
1. 不要写业务代码。
2. 不要安装依赖。
3. 不要绑定具体技术栈。
4. 完成后创建一个只包含 docs/PRD.md 的 PR。
```

合并前检查：

```text
只允许修改 docs/PRD.md。
确认无误后合并 PR。
```

---

## 21. 步骤 2：architecture-plan

目标：生成架构方案和 API 契约。

产出：

```text
docs/ARCHITECTURE.md
docs/API.md
```

提示词：

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 architecture-plan skill。

请基于当前 main 分支进行架构设计。

参考文件：
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md

本次只允许修改：
- docs/ARCHITECTURE.md
- docs/API.md

禁止修改：
- docs/PRD.md
- docs/DESIGN.md
- docs/TEST_PLAN.md
- docs/SECURITY.md
- docs/RELEASE.md
- AGENTS.md
- .agents/skills
- 任何业务代码

如果发现需要修改禁止文件，请不要修改，只在回复里列为建议。

请完成：
1. 更新 docs/ARCHITECTURE.md
2. 更新 docs/API.md
3. 给出推荐技术栈
4. 给出模块划分
5. 给出核心业务流程
6. 给出数据模型草案
7. 给出 API 契约
8. 给出权限模型
9. 给出任务队列 / 异步流程设计，如不需要请说明
10. 给出文件存储 / 第三方服务设计，如不需要请说明
11. 给出错误处理、日志和监控策略
12. 给出风险和回滚方案
13. 给出前端、后端实现顺序建议

要求：
1. 不要写业务代码。
2. 不要安装依赖。
3. 完成后创建一个只包含 docs/ARCHITECTURE.md 和 docs/API.md 的 PR。
```

合并前检查：

```text
只允许修改 docs/ARCHITECTURE.md 和 docs/API.md。
确认无误后合并 PR。
```

---

## 22. 步骤 3：qa-regression

目标：生成测试计划和测试门禁。

产出：

```text
docs/TEST_PLAN.md
```

提示词：

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 qa-regression skill。

请基于当前 main 分支生成测试计划。

参考文件：
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md
- docs/TEST_PLAN.md

本次只允许修改：
- docs/TEST_PLAN.md

禁止修改：
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md
- docs/DESIGN.md
- docs/SECURITY.md
- docs/RELEASE.md
- AGENTS.md
- .agents/skills
- 任何业务代码

如果发现需要修改禁止文件，请不要修改，只在回复里列为建议。

请完成：
1. 更新 docs/TEST_PLAN.md
2. 输出 P0 主流程测试用例
3. 输出异常流程测试用例
4. 输出权限测试用例
5. 输出边界测试用例
6. 输出回归测试清单
7. 输出阻塞问题
8. 输出后端 / 前端实现前必须满足的测试门禁

要求：
1. 不要写业务代码。
2. 不要安装依赖。
3. 测试用例必须可执行，不要空泛描述。
4. 完成后创建一个只包含 docs/TEST_PLAN.md 的 PR。
```

合并前检查：

```text
只允许修改 docs/TEST_PLAN.md。
确认无误后合并 PR。
```

---

## 23. 步骤 4：关闭 QA blocker

如果 QA 提出 blocker，使用 `architecture-plan` 关闭 blocker。
如果没有 blocker，可以跳过本步骤。

产出：

```text
docs/ARCHITECTURE.md
docs/API.md
```

提示词：

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 architecture-plan skill。

请基于当前 main 分支关闭 docs/TEST_PLAN.md 中列出的 blocker / 阻塞问题。

参考文件：
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md
- docs/TEST_PLAN.md

本次只允许修改：
- docs/ARCHITECTURE.md
- docs/API.md

禁止修改：
- docs/PRD.md
- docs/TEST_PLAN.md
- docs/DESIGN.md
- docs/SECURITY.md
- docs/RELEASE.md
- AGENTS.md
- .agents/skills
- 任何业务代码

如果发现需要修改禁止文件，请不要修改，只在回复里列为建议。

请重点明确：
1. 状态机规则
2. 数据模型唯一约束
3. 权限边界
4. token / code / id 的生成与校验规则
5. 失败状态和错误码
6. 并发与幂等策略
7. 外部服务失败模拟机制
8. 日志和审计规则

要求：
1. 不要写业务代码。
2. 不要安装依赖。
3. 输出本次关闭了哪些 blocker。
4. 如果仍有 blocker 无法关闭，请明确列出。
5. 完成后创建一个只包含 docs/ARCHITECTURE.md 和 docs/API.md 的 PR。
```

合并前检查：

```text
只允许修改 docs/ARCHITECTURE.md 和 docs/API.md。
确认无误后合并 PR。
```

---

## 24. 步骤 5：security-review

目标：生成安全审查和安全门禁。

产出：

```text
docs/SECURITY.md
```

提示词：

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 security-review skill。

请基于当前 main 分支执行安全审查。

参考文件：
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md
- docs/TEST_PLAN.md
- docs/SECURITY.md

本次只允许修改：
- docs/SECURITY.md

禁止修改：
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md
- docs/DESIGN.md
- docs/TEST_PLAN.md
- docs/RELEASE.md
- AGENTS.md
- .agents/skills
- 任何业务代码

如果发现需要修改禁止文件，请不要修改，只在回复里列为建议。

请重点检查：
1. 用户身份和鉴权
2. 权限边界和越权访问
3. token / code / id 是否可被猜测或滥用
4. 用户是否可能访问他人数据
5. 下载、上传、文件、Webhook、支付等高风险流程，如项目涉及
6. 日志是否可能泄露敏感信息
7. 第三方 API Key 和环境变量风险
8. 接口限流、防刷、防暴力枚举
9. 外部服务失败是否泄露内部错误
10. 管理员接口是否有额外保护

请完成：
1. 更新 docs/SECURITY.md
2. 输出风险等级
3. 输出 S0 / S1 阻塞项
4. 输出 S2 / S3 非阻塞建议
5. 输出后端实现必须遵守的安全门禁
6. 输出是否允许进入代码实现阶段

要求：
1. 不要写业务代码。
2. 不要安装依赖。
3. 高风险问题必须明确标记为阻塞。
4. 完成后创建一个只包含 docs/SECURITY.md 的 PR。
```

合并前检查：

```text
只允许修改 docs/SECURITY.md。
确认无误后合并 PR。
```

---

## 25. 步骤 6：devops-release

目标：生成发布、环境、部署、监控和回滚规划。

产出：

```text
docs/RELEASE.md
```

提示词：

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 devops-release skill。

请基于当前 main 分支进行发布和环境规划。

参考文件：
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md
- docs/TEST_PLAN.md
- docs/SECURITY.md
- docs/RELEASE.md

本次只允许修改：
- docs/RELEASE.md

禁止修改：
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md
- docs/DESIGN.md
- docs/TEST_PLAN.md
- docs/SECURITY.md
- AGENTS.md
- .agents/skills
- 任何业务代码

如果发现需要修改禁止文件，请不要修改，只在回复里列为建议。

请完成：
1. 更新 docs/RELEASE.md
2. 输出推荐部署路线
3. 输出环境变量清单
4. 输出本地开发环境要求
5. 输出构建与测试命令占位
6. 输出数据库迁移策略
7. 输出第三方服务配置要求，如项目涉及
8. 输出测试环境失败模拟开关要求，如项目涉及
9. 输出发布前检查清单
10. 输出发布后验证步骤
11. 输出监控和告警建议
12. 输出回滚方案
13. 输出是否具备进入代码实现阶段的发布准备条件

要求：
1. 不要写业务代码。
2. 不要安装依赖。
3. 不要擅自绑定具体部署平台；如果推荐 Vercel、Railway、Render、Docker 或其他方案，必须说明原因和限制。
4. 完成后创建一个只包含 docs/RELEASE.md 的 PR。
```

合并前检查：

```text
只允许修改 docs/RELEASE.md。
确认无误后合并 PR。
```

---

## 26. 步骤 7：开发前最终审查

目标：判断项目是否可以进入代码实现阶段。

产出：不修改文件，只输出审查结论。

提示词：

```text
请阅读 AGENTS.md、docs/README_GUIDE.md、TASK_TEMPLATE.md 和 PR_TEMPLATE.md。

使用 reviewer skill。

请基于当前 main 分支，对项目进入代码实现前的文档准备状态进行最终审查。

参考文件：
- AGENTS.md
- TASK_TEMPLATE.md
- PR_TEMPLATE.md
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md
- docs/TEST_PLAN.md
- docs/SECURITY.md
- docs/RELEASE.md
- .agents/skills

本次不允许修改任何文件。

请检查：
1. docs/PRD.md 是否足够指导 MVP。
2. docs/ARCHITECTURE.md 是否明确模块边界、状态机、数据流和关键技术决策。
3. docs/API.md 是否足够指导前后端实现。
4. docs/TEST_PLAN.md 是否覆盖主流程、异常、权限、边界和回归风险。
5. docs/SECURITY.md 是否覆盖权限、数据、日志、密钥和接口滥用风险。
6. docs/RELEASE.md 是否覆盖环境变量、部署、监控、回滚和发布验证。
7. 是否还有 S0 / S1 阻塞项。
8. 是否还有不适合进入 backend-implement / frontend-implement 的不确定项。
9. 是否建议进入代码实现阶段。

请输出：
1. 总体结论：可以进入代码实现 / 有条件进入 / 暂不建议进入。
2. 阻塞问题。
3. 非阻塞建议。
4. 进入代码实现后的第一批任务建议。
5. 推荐先使用 backend-implement 还是 frontend-implement。

要求：
1. 不要修改文件。
2. 只做审查。
3. 不要写业务代码。
4. 不要安装依赖。
```

---

## 27. 第二阶段：代码实现阶段

只有当 `reviewer` 结论为：

```text
可以进入代码实现
```

或：

```text
有条件进入
```

并且条件可接受时，才进入代码实现阶段。

---

## 28. 后端实现：backend-implement

目标：一次实现一个后端小任务。

提示词：

```text
请阅读 AGENTS.md、docs/README_GUIDE.md、TASK_TEMPLATE.md 和 PR_TEMPLATE.md。

使用 backend-implement skill。

请基于当前 main 分支实现一个后端 P0 小任务。

本次任务：
<填写具体后端任务，例如：实现用户登录接口 / 实现任务创建接口 / 实现订单创建接口>

参考文件：
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md
- docs/TEST_PLAN.md
- docs/SECURITY.md
- docs/RELEASE.md

本次只允许修改：
- <后端相关目录或文件>
- docs/API.md，如 API 行为确实变化
- docs/TEST_PLAN.md，如测试计划需要同步

禁止修改：
- AGENTS.md
- .agents/skills
- docs/PRD.md
- docs/ARCHITECTURE.md，除非明确说明必须调整
- docs/SECURITY.md，除非明确说明必须调整
- 无关前端文件

如果发现需要修改禁止文件，请不要修改，只在回复里列为建议。

要求：
1. 只实现本次指定后端能力。
2. 不要实现无关功能。
3. 参数校验完整。
4. 权限校验完整。
5. 错误处理符合 docs/API.md。
6. 数据写入符合 docs/ARCHITECTURE.md。
7. 必须考虑并发、幂等和安全门禁。
8. 不要在日志中泄露敏感信息。
9. 补充测试；如果暂时无法自动化测试，请提供手动验证步骤。
10. 完成后创建 PR。
```

---

## 29. 前端实现：frontend-implement

目标：一次实现一个页面或组件。

提示词：

```text
请阅读 AGENTS.md、docs/README_GUIDE.md、TASK_TEMPLATE.md 和 PR_TEMPLATE.md。

使用 frontend-implement skill。

请基于当前 main 分支实现一个 MVP 前端页面。

本次任务：
<填写具体页面，例如：首页 / 登录页 / 创建任务页 / 状态查询页 / 管理后台列表页>

参考文件：
- docs/PRD.md
- docs/DESIGN.md
- docs/API.md
- docs/TEST_PLAN.md

本次只允许修改：
- <前端页面或组件相关目录>
- docs/DESIGN.md，如页面说明需要同步
- docs/TEST_PLAN.md，如测试计划需要同步

禁止修改：
- AGENTS.md
- .agents/skills
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/API.md，除非接口联调发现必须调整
- 无关后端代码

如果发现需要修改禁止文件，请不要修改，只在回复里列为建议。

要求：
1. 只实现本次指定页面或组件。
2. 不要实现无关页面。
3. 页面主流程可用。
4. 必须包含加载态、空态、错误态。
5. 表单必须有基础校验。
6. 提交按钮必须防止重复提交。
7. API 异常必须给用户明确反馈。
8. 移动端基本可用。
9. 如缺少设计稿，请基于 docs/PRD.md 生成简洁可用的默认 UI，不要过度设计。
10. 补充测试或手动验证步骤。
11. 完成后创建 PR。
```

---

## 30. 实现后 QA 回归

每完成一个大功能后，使用 `qa-regression` skill 做回归。

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 qa-regression skill。

请基于当前代码实现和 docs/PRD.md、docs/API.md、docs/SECURITY.md，更新 docs/TEST_PLAN.md。

本次只允许修改：
- docs/TEST_PLAN.md

禁止修改：
- 其他所有无关文件
- 任何业务代码

请重点补充：
1. 当前功能主流程测试
2. 异常流程测试
3. 权限测试
4. 边界测试
5. 回归测试
6. 前后端联调验证
7. 阻塞问题
8. 是否建议合并
```

---

## 31. 实现后安全复查

涉及登录、权限、支付、文件、Webhook、管理员、用户数据等功能时，使用 `security-review` skill 复查。

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 security-review skill。

请基于当前代码实现和 docs/SECURITY.md 做安全复查。

本次只允许修改：
- docs/SECURITY.md

禁止修改：
- 其他所有无关文件
- 任何业务代码

请输出：
1. 新增风险
2. 阻塞项
3. 非阻塞建议
4. 是否允许继续合并
```

---

## 32. 发布前检查

上线前使用 `devops-release` 和 `reviewer` 进行最终检查。

### devops-release

```text
请阅读 AGENTS.md 和 docs/README_GUIDE.md。

使用 devops-release skill。

请基于当前项目代码和 docs/RELEASE.md 更新发布方案。

本次只允许修改：
- docs/RELEASE.md

禁止修改：
- 其他所有无关文件

请完成：
1. 环境变量检查
2. 构建命令检查
3. 测试命令检查
4. 数据库迁移检查
5. 发布前检查清单
6. 发布后验证步骤
7. 监控和告警
8. 回滚方案
```

### reviewer

```text
请阅读 AGENTS.md、docs/README_GUIDE.md、TASK_TEMPLATE.md 和 PR_TEMPLATE.md。

使用 reviewer skill。

请对当前项目或当前 PR 进行最终审查。

本次不允许修改任何文件。

请检查：
1. 是否符合 PRD
2. 是否符合架构和 API
3. 是否超出 MVP 范围
4. 是否缺少测试
5. 是否缺少文档更新
6. 是否存在安全风险
7. 是否存在发布风险
8. 是否存在明显回归风险
9. 是否建议合并或上线

请输出：
通过 / 有条件通过 / 阻塞。
```

---

## 33. 合并冲突处理原则

如果出现：

```text
Merge conflicts
```

先不要直接解决。

先判断冲突文件是否属于本次任务允许修改的文件。

### 33.1 如果冲突文件不是本次允许修改的文件

直接关闭 PR，不要合并。

然后重新开一个干净任务。

示例：

如果本次任务是 `security-review`，只允许修改：

```text
docs/SECURITY.md
```

但冲突文件是：

```text
docs/API.md
docs/ARCHITECTURE.md
```

说明分支污染，应关闭 PR 重跑。

### 33.2 如果冲突文件是本次允许修改的文件

可以进入冲突解决。

解决原则：

* 删除冲突标记
* 保留最终需要的内容
* 不要同时保留重复段落
* 不确定时关闭 PR，重新开小任务

冲突标记包括：

```text
<<<<<<<
=======
>>>>>>>
```

这些标记必须全部删除。

---

## 34. 防冲突铁律

以后所有项目都必须遵守：

```text
1. 一个 skill 一个任务。
2. 一个任务一个 PR。
3. 一个 PR 合并后，再跑下一个 skill。
4. 每次提示词必须写“本次只允许修改”。
5. 每次提示词必须写“禁止修改”。
6. Codex 想改禁止文件时，只允许在回复里列建议。
7. 出现 Merge conflicts，不要硬解，先判断是否分支污染。
8. 如果冲突文件不是本次应该修改的文件，直接关闭 PR，重新开干净任务。
9. 不要把多个文档阶段攒在一个 PR 里。
10. 不要让 Codex 在未合并的旧分支上继续追加新阶段任务。
```

---

## 35. 最终标准流程简表

```text
0. 从母仓库创建子仓库

1. pm-scope
   → docs/PRD.md
   → 合并 PR

2. architecture-plan
   → docs/ARCHITECTURE.md + docs/API.md
   → 合并 PR

3. qa-regression
   → docs/TEST_PLAN.md
   → 合并 PR

4. 如果有 QA blocker：
   architecture-plan
   → docs/ARCHITECTURE.md + docs/API.md
   → 合并 PR

5. security-review
   → docs/SECURITY.md
   → 合并 PR

6. devops-release
   → docs/RELEASE.md
   → 合并 PR

7. reviewer
   → 开发前最终审查
   → 不修改文件

8. backend-implement
   → 一个后端小任务
   → 合并 PR

9. frontend-implement
   → 一个前端小任务
   → 合并 PR

10. qa-regression / security-review / devops-release / reviewer
    → 上线前检查
```

---

## 36. 最短记忆版

```text
TASK_TEMPLATE.md：开工前用，防止任务说不清。
Skill：执行中用，决定 Codex 扮演什么角色。
PR_TEMPLATE.md：收工前用，防止 PR 乱合并。
```

```text
想法 → pm-scope
PRD → architecture-plan
架构/API → qa-regression
测试 blocker → architecture-plan 补齐
安全 → security-review
发布 → devops-release
开工前检查 → reviewer
写后端 → backend-implement
写前端 → frontend-implement
上线前 → qa + security + devops + reviewer
