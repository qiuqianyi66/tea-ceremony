---
name: data-model
description: tea 数据模型——表结构、关系、幂等键、软删除、迁移规则。动数据库前必读；表结构以本文件 + 迁移脚本为准。
---

# 数据模型（data-model）

> 来源：DATABASE_ER.md + backend/app/models/。后端重写为 Spring Boot + JPA 时，表结构保持兼容，Entity 映射本文件。

## 1. 表清单与关系

```
tea_regions ←── teas ──→ tea_processes
     ↑            |             ↑
     |            |             |
tea_relations ←───┼───→ tea_people
     |            |             |
     ↓            ↓             ↓
tea_poems     teawares    tea_etiquettes

users ──→ tasting_records ──→ teas
users ──→ garden_plants
```

> AI / 遥测 / 实验 / 记忆层的 13 张增量表（V3–V12）见 §7，本图只画文化与核心业务表。

## 2. 表结构

### teas（茶叶主表）
| 字段 | 类型 | 说明 |
|---|---|---|
| id | SERIAL PK | |
| name | VARCHAR(100) | 茶名 |
| category | VARCHAR(20) | 六大茶类 |
| origin | VARCHAR(200) | 产地 |
| region_id | INT FK→regions | 产区 |
| process_id | INT FK→processes | 工艺 |
| season | VARCHAR(20) | 明前/雨前/秋茶等 |
| grade | VARCHAR(50) | 等级 |
| altitude | VARCHAR(50) | 海拔 |
| best_temp | INT | 最佳水温 |
| best_time | INT | 最佳时间 |
| infusions | INT | 可冲泡次数 |
| flavor | JSONB | 风味标签 |
| story | TEXT | 文化故事 |
| description | TEXT | 简介 |
| historical_period | VARCHAR(100) | 历史时期 |
| water_requirement | VARCHAR(100) | 水质要求 |

### tea_regions（茶山产区）
id, name, province, latitude, longitude, altitude, climate, soil, history, famous_for(JSONB)

### tea_processes（制茶工艺）
id, tea_category, name, summary, steps(JSONB `[{order,name,desc,duration,temp}]`)

### tea_people（茶人历史）
id, name, dynasty, title, identity, description, contribution, quote, related_tea_ids(JSONB)

### tea_poems（茶诗词）
id, title, author, dynasty, content, related_tea_ids(JSONB), description

### teawares（茶器）
id, name, ware_type, material, capacity, origin, dynasty, craft, description, culture_story, bonus(JSONB), recommended(JSONB), rarity

### tea_etiquettes（茶礼）
id, name, occasion, description, steps(JSONB)

### tea_relations（知识图谱关系）
id, source_type, source_id, target_type, target_id, relation

### users（用户）
id, username(UNIQUE), display_name, level, xp, preferred_type, preferred_temp, preferred_aroma(JSONB), preferred_ware_id

### tasting_records（品鉴记录）
id, user_id(FK), tea_id, tea_name, brew_temp, brew_time, infusions, dimensions(JSONB 八维), overall_score, process_factor, water_type, ware_id, aroma_type, notes, weather, mood

### garden_plants（茶园种植）
user_id, client_id, 状态（幂等 upsert 键 `user_id + client_id`）

## 3. 数据约束

| 约束 | 规则 |
|---|---|
| 幂等键 | `tasting_records` / `garden_plants`：`user_id + client_id` 唯一 |
| 工艺系数 | 前端计算（温度/时间/茶器/水源因子），实际 ≤ 1.0；后端透明存储不校验 |
| 八维评分 | 各维度 1 - 5（前端 `TasteDimensions`：bitterness 为反向维度；overall 1-10） |
| 软删除 | 引入时统一 `@SQLDelete` + `@SQLRestriction`（JPA）；VO 禁透出 `isDeleted` |
| 审计字段 | 统一 created_at / updated_at / created_by（`@MappedSuperclass`） |
| 金额 | `Integer`（分）；时间 `LocalDateTime` |

## 4. 迁移规则

- 🔴 Schema 变更只走 Flyway（目标）/ Alembic（过渡期），**禁生产 `ddl-auto: update`**。
- 🔴 迁移必须成对可回滚：`changes/{feat-name}/db-migrations.sql`（up）+ `rollback.sql`（down），upgrade/downgrade 往返测试通过才可提交。
- 🔴 禁手改已应用的历史迁移文件；追加新迁移。
- 🟢 大表变更（加列默认值 / 重建索引）评估锁表窗口，走预发验证。
- 🟢 索引命名 `ix_{table}_{col}`、唯一约束 `uk_{table}_{col}`、外键 `fk_{table}_{col}`，显式声明。

## 5. 数据规模目标

teas 200 / tea_regions 50 / tea_processes 6 / tea_people 100 / tea_poems 500 / teawares 50 / tea_etiquettes 20 / tea_relations 1000+

## 6. 文化数据纪律

- 🟢 茶叶分类按六大茶类，冲泡参数符合茶类常识（`tea-tasting` 基准表）。
- 🔴 不编造茶名 / 茶器 / 历史人物；不确定标 "待核实"；优先用 `src/data/` 已有数据。

## 7. AI / 遥测 / 实验 / 记忆层表（V1 + V3–V12 增量）

> 全库 24 张表：§2 覆盖文化/核心 11 张，本节覆盖其余 13 张。字段以 `backend/src/main/resources/db/migration/` 脚本为准，本节只列写代码前必知的关键字段与约束。

### 7.1 AI 会话与知识检索（V3）

- `culture_chunks` — 文化知识分块 + 向量：`source_type`/`source_id` 指向源表，`chunk_text`、`metadata JSONB`、`embedding vector(1024)`（pgvector）、`status`（默认 `pending`，embedding 就绪后 `ready`）。检索侧只取 `status='ready'`。
- `ai_chat_sessions` — 一次对话一行：`user_id`、`topic`、`agent`。
- `ai_messages` — 会话消息：`session_id` FK、`role`（user/assistant/tool）、`content`、`agent`、`tokens`（该条消耗）。

### 7.2 AI 成本与提示词（V1）

- `ai_usage_logs` — 逐次调用记账：`user_id`、`agent`、`model`、`tokens_in`/`tokens_out`、`latency`、`prompt_version`。**成本与延迟看本表**。
- `agent_prompts` — 提示词版本库：`agent` + `version`、`content`、`status`（默认 `draft`）。运行时按 active 版本加载。

### 7.3 评测与实验（V5 / V9 / V10）

- `ai_eval_traces` — 四层归因 Trace（append-only）：`session_id`、`request_id UUID`、`agent_type`、`input_layer`（原问 + 意图）、`context_layer`（历史锚定 + 检索命中快照）、`plan_layer`（路由 + 复杂度）、`exec_layer`（工具调用 + 降级标记）、`output`、`tokens_in/out`、`latency_ms`、`error_code`。V10 增 `quality_layer JSONB`：离线评分 relevance/groundedness/actionability/tone（各 1–5）+ overall + judge_version；`NULL` = 未评分。索引 `idx_eval_traces_unjudged` 只扫「未评分且无错误」行。
- `ab_experiments` — A/B 实验：`exp_key` 唯一（如 `ai.fallback.enabled`）且作分桶哈希前缀；`status` CHECK ∈ draft/running/paused/stopped；`traffic_percent` 0–100 CHECK；`variants`/`guardrail` JSONB；`stop_reason` 自动回滚写 `auto_rollback: <指标>`。**不落 assignment 表**——分桶无状态，按 client_id 哈希现算。

### 7.4 遥测（V8）

- `telemetry_events` — 遥测原始行：`client_event_id`/`client_id`/`session_id` UUID、`event_type`（error/metric）、`route`、错误定位（`fingerprint`/`message`/`stack`/`source_file`+`line_no`+`col_no`）、指标（`metric_name`/`metric_value`/`metric_rating`）、`occurred_at`（客户端时钟）/`received_at`（服务端时钟）。
- `error_fingerprints` — 错误指纹聚合：`fingerprint` 唯一、`occurrences`/`affected_sessions` 计数、`review_status`（默认 `pending`）+ `reviewed_by`/`reviewed_at`/`review_note`。
- `slo_snapshots` — SLO 快照：`window_start`/`window_end`、`metric`、`p75`、`sample_count`、`slo_target`、`slo_met`。

### 7.5 运行时技能、画像与能量（V6 / V12 / V4）

- `agent_skills` — 运行时领域技能段：`(agent, domain)` 唯一，`skill TEXT` 为注入上下文的子指令，`status` 默认 active。
- `user_memory` — 跨会话画像：`(user_id, key)` 唯一，`key` CHECK ∈ preference/restriction/habit，`value` 是 ≤50 字摘要，同 key 合并写回不追加行；`source_session_id` 不建 FK（会话删后画像按隐私红线保留）；`user_id` FK → `users`。
- `garden_energy_events` — 茶园能量流水：`user_id`、`client_id`、`amount`、`source`（S1 仅 `tasting`，brew/streak/quest 预留）、`collected_at`（NULL = 未收）。

### 7.6 读法

- 写 AI / 遥测 SQL 前读本节 + 对应迁移脚本；`ai_usage_logs`（成本）与 `ai_eval_traces`（归因）职责不同，别混用。
- 新增 AI / 遥测表属 L3：同时更新本节与 `.harness/changes/` 迁移对。
