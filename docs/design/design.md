# 技术方案：CMF 智能设计工作台

## 一页架构

```
用户操作 → [P2 参数面板] → 需求对象 → [Agent A 需求解析]
                                        ↓
                          [Agent B 方案生成] ← [rules.md 知识组件]
                                        ↓
                          [Agent C 机理校核] → 否决/通过
                                        ↓
                          [Agent D 潮流评审] → 评分排序
                                        ↓
                          [人工确认] → 决策日志 → [P2 预览 + 导出]
```

全部逻辑内嵌在单文件 `docs/prototype/index.html` 中，通过模块化的 JS 对象实现职能隔离；生产化时可1:1拆成独立模块文件。

## 模块与边界

| 模块 | 负责人 | 职责 | 目录边界 | 明确不做 |
|---|---|---|---|---|
| 需求与契约 | P0 | `spec.md`、`design.md`、`tasks.json`、门禁判定、合并 | `docs/specs/`、`docs/design/`、`docs/tasks/` | 不写业务代码 |
| 设计内核 | P1 | 规则库、Agent A/B/C/D 算法、评分模型 | `index.html` 中 `COLORS/MATERIALS/PROCESSES/STYLES/RULES` 与 `agentA~D` | 不碰 UI DOM 渲染 |
| 交互前端 | P2 | 参数面板、方案卡片、SVG 预览、导出按钮 | `index.html` 中 `initUI/render*/drawProduct/export*` | 不改规则与评分 |
| 平台与数据 | P3 | 部署说明、资料索引、运行验证 | `docs/deploy.md`、`README.md` | 不改设计规则 |
| 独立评审 | P4 | 里程碑评审、问题清单 | `docs/review/` | 只审不改 |

## 接口契约（本文件最关键的一节）

### 契约 1：需求对象（P2 → Agent A）

```json
{
  "objectType": "phonecase",
  "unit": "mm",
  "params": {
    "primaryColor": "blue",
    "material": "pc",
    "processes": ["matte"],
    "style": "tech",
    "budget": 80
  }
}
```

| 字段 | 类型 | 单位 | 必填 | 取值范围 | 说明 |
|---|---|---|---|---|---|
| objectType | string | — | 是 | phonecase / earbuds / watch | 产品类别 |
| unit | string | — | 是 | mm | 全局单位 |
| params.primaryColor | string | — | 是 | 见 COLORS 枚举 | 主色调 id |
| params.material | string | — | 是 | pc/alu/glass/ceramic/silicone/bamboo/steel | 主体材料 id |
| params.processes | string[] | — | 是 | 见 PROCESSES 枚举 | 表面工艺 id 数组 |
| params.style | string | — | 是 | tech/business/youth/eco/luxury | 风格意图 |
| params.budget | number | 元 | 是 | 20–200 | 成本上限 |

### 契约 2：候选方案（Agent B → Agent C/D → P2）

```json
{
  "id": "P1",
  "name": "保守方案",
  "objectType": "phonecase",
  "material": "pc",
  "color": "blue",
  "processes": ["matte"],
  "cost": 15,
  "pass": true,
  "reasons": [],
  "score": 91,
  "dims": { "色彩适配": 90, "潮流趋势": 86, "风格匹配": 100, "成本友好": 93 }
}
```

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| id | string | 是 | P1/P2/P3 |
| material | string | 是 | 材料 id |
| color | string | 是 | 颜色 id |
| processes | string[] | 是 | 工艺 id 数组，空数组表示无附加工艺 |
| cost | number | 是 | 材料成本 + 各工艺成本（元） |
| pass | boolean | 是 | 是否通过机理与成本校核 |
| reasons | string[] | 是 | 否决原因，通过时为空数组 |
| score | number | 是 | 0–100，未通过时为 0 |
| dims | object | 是 | 四维评分明细 |

### 契约 3：导出结果（P2 → 用户）

```json
{
  "objectType": "phonecase",
  "unit": "mm",
  "params": { "primaryColor": "blue", "material": "pc", "processes": ["matte"], "style": "tech", "budget": 80 },
  "result": {
    "status": "ok",
    "planId": "P1",
    "planName": "保守方案",
    "score": 91,
    "estimatedCost": 15,
    "geometry": { "format": "svg-inline", "preview": "index.html#stage" }
  },
  "audit": {
    "agents": ["A","B","C","D"],
    "decisions": [ { "t": "21:30:00", "agent": "C", "type": "ok", "msg": "..." } ],
    "humanConfirmed": true
  }
}
```

## 契约变更流程

任何 schema 修改 → 在飞书发「接口变更审批」（写明改什么、影响谁、谁签字）→ P0 批准 → 更新本文件 → 通知所有受影响方。**未走流程的 schema 改动，一律在合并时打回。**

## 状态与数据

- 项目文件：本地 Git 仓库 `cmf-smart-design/`，单文件原型免构建。
- 数据策略：全部内存态，刷新即重置；导出文件由用户本地保存。
- 账号体系：首版不需要（见 spec.md「明确不做」）。

## 待定项

| 待定内容 | 需要什么实测才能定 | 谁负责 |
|---|---|---|
| 线上部署平台 | 各平台对单文件 HTML 的支持与访问速度实测 | P3 |
| 评分权重是否需调整 | 3 组真实用户试用后的主观评分对比 | P1 + P4 |
