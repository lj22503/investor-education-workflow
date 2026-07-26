# investor-education-workflow — neat-freak 知识收尾报告

**收尾时间**：2026-07-25
**收尾路径**：轻量路径（Skill 包 + Anthropic Skills 格式 v1.2.0，基于 LLM Wiki 机制，已有 recent neat-freak 风格 commit `6967d41` README 重写 + 免责声明，HEAD 干净）
**收尾者**：neat-freak（v3.0.0）

---

## 一、影响（用户视角）

- **本次整体良好**：命名一致、SKILL.md 与 clawhub.yaml 版本**一致**（都是 1.2.0）—— 与 idx 26 investment-advisory-workflow 同款正面案例，**两个连续的 SKILL 包项目都做到版本对齐**。
- **唯一遗留**：evolve-test/ 目录未 gitignore，与 idx 24/25/26 同款。
- **5 大模块 + LLM Wiki 三层架构**：是用户沉淀的"知识库优先"内容生产模式（投资领域类比 = 投教素材 → Wiki 编译 → 应用查询）。

## 二、现役事实矩阵

| 事实面 | 状态 | 证据 |
|--------|------|------|
| 代码 | `not-applicable` | 无运行时代码；纯 Markdown + YAML Skill 定义 |
| 运行态 | `verified-current` | HEAD `6967d41` README 重写 + 免责声明；v1.2.0 提示词优化基于 DAIR-AI 方法论（commit `7002ea4`） |
| 文档 | `verified-current` | SKILL.md 10KB + README.md 5KB + references/ 3 文件（five-modules + four-experts + llm-wiki）+ templates/ 1 文件 |
| 规则 | `not-applicable` | 无 CLAUDE.md / AGENTS.md |
| 记忆 | `not-applicable` | 无 |
| 工作区 | `verified-current` | 新建 `.neat-freak/`；HEAD 干净，无未提交改动 |

## 三、关键发现

### 3.1 命名 + 版本一致 ✅

| 文件 | version |
|------|---------|
| SKILL.md frontmatter | 1.2.0 |
| clawhub.yaml | 1.2.0 |

→ 两版本对齐（连续第二个项目做到）。与 idx 24/25 错位案例形成对比。

### 3.2 命名一致 ✅

| 维度 | 名字 |
|------|------|
| 本地目录 | `investor-education-workflow` |
| GitHub remote | `lj22503/investor-education-workflow` |
| SKILL.md name | `investor-education-workflow` |
| clawhub.yaml name | `investor-education-workflow` |

→ 四层一致。

### 3.3 核心流程

```
触发需求 → ① 检索知识库 → ② 定向搜索 → ③ 转译大白话 → ④ 多形式输出 → ⑤ 反馈入库
```

→ 5 阶段：**触发 → 检索 → 搜索 → 转译 → 输出 → 入库**（实际是 6 步）。

### 3.4 5 大模块知识库

| 模块 | 主题（推测） |
|------|------------|
| 基本功 | 投资基础（PE/ROE/估值等） |
| 风险扫描 | 风险识别 |
| 行为管理 | 行为金融/偏差 |
| 规划 | 资产配置/退休/教育金 |
| 陪伴 | 投后/客户陪伴 |

### 3.5 LLM Wiki 三层架构

| 层级 | 内容 |
|------|------|
| 原始素材 | knowledge/raw/（只读） |
| Wiki 编译 | knowledge/wiki/{concepts,entities,patterns,topics}/ |
| 应用查询 | 通过 SKILL 检索/调用 |

→ 与 idx 22 investment-buddy-pet "Karpathy LLM Wiki 思路" 相似——是 lj 跨项目通用的知识管理方法论。

### 3.6 SKILL.md §不适用边界

> NOT for: 推荐具体产品、代客理财、短期预测。

→ 与 idx 26 investment-advisory-workflow 类似，**三连 NOT**：不推荐 / 不代客 / 不预测。

### 3.7 SKILL.md §related_skills

`related_skills: [investment-advisory-workflow, investment-workflow, fund-analyzer-pro, holding-diagnoser, expression-layer, ljg-skills]`

→ 互引 idx 25 + idx 26 + ljg-skills（主工作空间）。

### 3.8 SKILL.md §意图标记

按 clawhub.yaml features："意图标记（intent/mold/audience）" —— 三标签：
- `intent`：用户的真实意图（推测）
- `mold`：内容形式（文字/视频/音频）
- `audience`：目标受众

→ 类似 lj 用户偏好的"目标导向"方法论。

### 3.9 与 idx 26 投资顾问 vs 投教对照

| 维度 | investment-advisory-workflow（idx 26） | investor-education-workflow（idx 27） |
|------|--------------------------------------|--------------------------------------|
| 定位 | 投顾（对客户） | 投教（教育客户） |
| 场景数 | 5 个 | 5 个（推测） |
| 思维模型 | 四专家 + 5 场景驱动 | 四专家 + 5 模块 + LLM Wiki |
| 知识库 | 共享 Skill 15 个 | 5 大模块 + Wiki 三层 |
| 版本对齐 | ✅ v1.3.0 | ✅ v1.2.0 |

→ 都是 v1.2.0+ 项目，**输出物差异**：投顾输出诊断报告 vs 投教输出教育内容。

### 3.10 5 commit 历史

```
6967d41 docs: 重写 README，场景前置，新增 FAQ + 触发词映射 + 免责声明
7002ea4 feat: 提示词优化 v1.2.0 - 基于DAIR-AI方法论
cf3b32f feat: 更新 clawhub.yaml 描述 - 投教工作流 v1.2.0
ca4a7c0 chore: 更新 clawhub.yaml repository 指向独立仓库
d20556e chore: 合并远程仓库内容
```

→ 5 commit，从 one-person-ceo-skills 拆分 → v1.2.0 提示词优化 → README 重写（与 idx 25/26 同模式）。

## 四、改动 / 新建

| 文件 | 动作 | 原因 |
|------|------|------|
| `.neat-freak/reports/investor-education-workflow-2026-07-24.md` | 新建 | 本次 audit trail |

## 五、待你确认（未确认前不动作）

1. **evolve-test/**：建议 .gitignore（与 idx 24/25/26 同款）
2. **CLAUDE.md 是否创建**：项目无 agent 规则文件

## 六、遗留

- SKILL.md 完整 5/6 阶段流程定义未读全文
- references/five-modules.md + four-experts.md + llm-wiki.md 全文未读
- templates/education-template.md 模板未读
- evolve-test/ 实际内容未看

---

*收尾完成度：5 事实面已标注（记忆 not-applicable，规则 not-applicable 缺文件）。报告基于 commit `6967d41`（HEAD，分支 main）。本项目版本对齐（SKILL.md + clawhub.yaml 同 v1.2.0）是连续第二个正面对照案例。如需重新跑请清空 `.neat-freak/reports/` 后重跑。*