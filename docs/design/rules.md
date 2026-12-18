# CMF 设计规则库（知识组件）

> 本文件是 P1 设计内核的唯一规则依据。规则以数据形式封装在 `index.html` 的 `RULES/MATERIALS/PROCESSES/COLORS/STYLES` 组件中，可独立更新而不改算法。
> 对应趋势要点中的「知识组件化」与「机理约束」，也是本项目最容易被漏掉、但最体现理论深度的文件。

## 一、参数含义

### 颜色（Color）

| id | 名称 | 色值 | 色系 family |
|---|---|---|---|
| black | 曜石黑 | #23252b | neutral |
| silver | 月光银 | #c9ced6 | metal |
| gray | 钛空灰 | #6f7681 | metal |
| blue | 雾霾蓝 | #708fb4 | cool |
| orange | 珊瑚橙 | #f08a5d | warm |
| green | 薄荷绿 | #83b79c | natural |
| pink | 樱花粉 | #e7a9b8 | warm |
| gold | 香槟金 | #d6b987 | metal |
| white | 陶瓷白 | #efeee8 | neutral |

### 材料（Material）

| id | 名称 | 纹理 texture | 材料成本(元) | 兼容工艺 |
|---|---|---|---|---|
| pc | PC 聚碳酸酯 | plastic | 12 | matte, spray, imd, plating, laser |
| alu | 铝合金 6063 | metal | 28 | anodize, sandblast, brushed, polish, laser |
| glass | 钢化玻璃 | glass | 22 | printing, sandblast, coating, laser |
| ceramic | 氧化锆陶瓷 | ceramic | 65 | polish, sandblast, laser |
| silicone | 液态硅胶 | soft | 8 | spray, matte, laser |
| bamboo | 竹木复合 | wood | 18 | sanding, spray, laser |
| steel | 304 不锈钢 | metal | 35 | brushed, polish, sandblast, plating, laser |

### 工艺（Process）及附加成本

| id | 名称 | 成本(元) |
|---|---|---|
| anodize | 阳极氧化 | 10 |
| sandblast | 喷砂 | 5 |
| brushed | 拉丝 | 6 |
| polish | 抛光 | 5 |
| matte | 磨砂 | 3 |
| plating | 电镀 | 12 |
| imd | IMD 模内装饰 | 9 |
| laser | 激光雕刻 | 4 |
| spray | 喷涂 | 4 |
| printing | 丝印 | 3 |
| coating | 镀膜 | 8 |
| sanding | 打磨 | 2 |

## 二、约束区间（硬约束，违反即否决）

### 约束 1：材料-工艺兼容性

机理依据：阳极氧化是铝的表面电化学处理，不能用于塑料；IMD 是模内装饰，适用于注塑件而非金属。

- 实现：`RULES.compat[material]` 列出允许工艺白名单。
- 判定：`processes` 中任一工艺不在白名单 → `pass=false`，原因「工艺不兼容」。
- 界面：不兼容工艺选项置灰，点击提示机理约束。

### 约束 2：成本上限

- 计算：`cost = 材料成本 + Σ(工艺成本)`。
- 判定：`cost > budget` → `pass=false`，原因「成本超限」。
- 边界：预算最低 20 元，可能导致全部方案被否决，此时界面明确提示而非返回空成功。

## 三、评价指标（软约束，用于评分排序）

### 指标 1：色彩-材料适配（权重 0.30）

依据纹理类型给色系适配系数：

| 纹理 | metal | neutral | cool | warm | natural |
|---|---|---|---|---|---|
| metal | 1.0 | 0.9 | 0.7 | 0.55 | 0.5 |
| plastic | 0.7 | 0.9 | 0.9 | 0.95 | 0.75 |
| soft | 0.5 | 0.85 | 0.8 | 0.95 | 0.9 |
| wood | 0.35 | 0.85 | 0.5 | 0.7 | 1.0 |
| glass | 0.8 | 0.9 | 0.95 | 0.8 | 0.6 |
| ceramic | 0.7 | 1.0 | 0.85 | 0.85 | 0.7 |

### 指标 2：色彩潮流趋势（权重 0.25）

基于趋势要点给出的示例分值（0–100）：green 90、orange 88、blue 86、white 85、pink 84、gold 83、black 82、gray 80、silver 78。

### 指标 3：风格-色彩匹配（权重 0.20）

| 风格 | 适配色 |
|---|---|
| 科技极简 tech | black, silver, gray, blue |
| 商务稳重 business | black, gray, gold, silver |
| 年轻活力 youth | orange, pink, green, blue |
| 环保自然 eco | green, white, black |
| 奢华质感 luxury | gold, black, white |

匹配=1.0，不匹配=0.55。

### 指标 4：成本友好度（权重 0.15）

`costFit = max(0, 1 - (cost / budget) × 0.35)`

### 指标 5：工艺可靠性（权重 0.10）

工艺数 ≥ 2 得 0.95，否则 0.80。依据：适度工艺组合体现完整表面处理方案。

### 综合评分

`score = round(100 × (0.30×色彩适配 + 0.25×潮流趋势 + 0.20×风格匹配 + 0.15×成本友好 + 0.10×工艺可靠))`

## 四、方案生成策略（Agent B）

| 方案 | 策略 | 意图 |
|---|---|---|
| P1 保守 | 沿用用户首选材料、颜色、工艺 | 风险最低，忠实于用户输入 |
| P2 均衡 | 同材料替换为性价比更高的工艺（保留 laser） | 成本优化 |
| P3 大胆 | 材料按有序表偏移 +2 位，颜色换为风格推荐色，工艺重选 | 差异化与潮流表达 |

> 生成策略是可替换的知识组件；评分与校核逻辑不依赖具体策略，因此后续可加 P4/P5 方案而不动内核。

## 五、规则更新流程

1. P1 提出规则变更 → 写明机理依据与影响范围；
2. P4 评审是否有据、是否引入回归；
3. P0 批准后更新本文件与 `index.html` 中的常量；
4. 在 `docs/evidence/` 补一条边界用例验证记录。
