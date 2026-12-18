# 测试用例集

> 执行方式：打开 `docs/prototype/index.html`，按步骤操作；结论记入 `docs/evidence/`。
> 共 12 条，覆盖正常流程、机理约束、边界与导出。

## 正常流程

| 用例 | 输入/操作 | 预期结果 | 结论 |
|---|---|---|---|
| TC-01 | 默认参数（手机壳/雾霾蓝/PC/磨砂/科技极简/¥80）点击启动 | A→B→C→D 依次执行，生成 3 个方案，日志≥5 条 | 待执行 |
| TC-02 | TC-01 后观察 P1 保守方案 | pass=true，评分 0–100，四维明细齐全 | 待执行 |
| TC-03 | 点击 P1 方案卡片 | 人工确认写入日志，"人工确认"Agent 点亮，预览更新 | 待执行 |
| TC-04 | 切换产品为"无线耳机"后重启 | 预览 SVG 渲染为耳机形态，无报错 | 待执行 |
| TC-05 | 切换产品为"智能手表"后重启 | 预览 SVG 渲染为手表形态，无报错 | 待执行 |

## 机理约束（否决）

| 用例 | 输入/操作 | 预期结果 | 结论 |
|---|---|---|---|
| TC-06 | 选材料 PC，查看工艺列表 | 阳极氧化、拉丝、抛光置灰；点击置灰项提示机理约束 | 待执行 |
| TC-07 | 构造 PC + 阳极氧化组合并校核 | pass=false，原因含"工艺不兼容" | 待执行 |
| TC-08 | 预算调至 ¥20，重启协同 | 成本超过 20 的方案被否决，原因含"成本超限"；若全部否决界面明确提示 | 待执行 |
| TC-09 | 选材料陶瓷（成本65）+ 预算 ¥40 | 陶瓷相关方案成本超限被否决 | 待执行 |

## 评分与排序

| 用例 | 输入/操作 | 预期结果 | 结论 |
|---|---|---|---|
| TC-10 | 风格选"环保自然"、颜色选薄荷绿 | 薄荷绿方案色彩潮流分较高，bestPlan 优先推荐匹配风格方案 | 待执行 |

## 导出

| 用例 | 输入/操作 | 预期结果 | 结论 |
|---|---|---|---|
| TC-11 | 采纳方案后点"导出 JSON 契约" | 下载 .json，含 result 与 audit.decisions 决策链 | 待执行 |
| TC-12 | 点"导出 BOM 清单"与"导出设计说明" | 下载 .csv（含成本合计）与 .txt（含校核结论、评分、日志） | 待执行 |

## Golden cases（可复现基准）

```json
[
  {"id":"G-01","params":{"color":"blue","material":"pc","processes":["matte"],"style":"tech","budget":80},
   "expect":{"P1_pass":true,"P1_score_min":80,"best":"P1"}},
  {"id":"G-02","params":{"color":"gold","material":"ceramic","processes":["polish"],"style":"luxury","budget":40},
   "expect":{"all_pass":false,"reason_contains":"成本超限"}},
  {"id":"G-03","params":{"color":"green","material":"pc","processes":["anodize"],"style":"eco","budget":100},
   "expect":{"anodize_blocked":true,"reason_contains":"工艺不兼容"}}
]
```

> 说明：G-01 已由 Node 算法测试实测通过（P1 得分 91、best=P1、违规组合被否决），详见 `docs/evidence/T-007.md`。其余用例请在浏览器端补齐结论。
