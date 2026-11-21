# 使用手册

## 界面（`python -m src.cli serve`）

| 页面 | 功能 |
|---|---|
| 项目概览 | 各品种预测结果、任务进度环、数据/基本面缺口提示与一键补齐 |
| LLM 抽取配置 | API / 手动双模式；复制提示词、回填 JSON、查看入库质量 |
| 数据管理 | 行情快照、因子与置信度、覆盖率、清洗日志 |
| 模型与回测 | 三模型指标对比、残差诊断、灵敏度、季节形状、特征重要性、回测明细 |
| 预测结果 | 区间带图、多跨度对比、三情景、九项逻辑校验、模型构成 |
| 系统设置 | 运行环境、开源许可、参数 JSON |
| 关于 | 数据来源与授权、免责声明 |

## 双模式 LLM 抽取（同一契约）

两条通道共用同一份提示词模板、同一个 JSON Schema、同一套三层校验（结构 → 约束 → 业务）。

**手动模式**：

```bash
python -m src.cli prompt --variety corn --as-of 2026-09-30   # 导出提示词
# 粘贴到任意联网模型 → 拿回 JSON
python -m src.cli extract --variety corn --json-file data/output/pasted.json
```

**API 模式**（模型需自带检索能力，或用 `responses` + web_search 工具）：

```bash
export HARVESTCAST_API_KEY=sk-xxx
python -m src.cli api --variety corn
```

Schema 要点：`factor_id`/`direction`/`confidence`/`source_url`/`evidence_quote` 逐条强制；
含「目标价、预计涨到」等价格预测表述、`as_of_date` 晚于截止日、来源缺失（`N/A`）的记录直接拒收。

## 预测输出

```text
玉米（C） 截止 2026-11
目标期      2027-09 / 2027-10 / 2027-11
预测价格    2,255 元/吨   [1,976, 2,573] (80%)
上涨概率    64%   预期变动 +3.8%
模型权重    gbm 0.14 / sarimax 0.06 / seasonal_baseline 0.80
逻辑校验    warn（缺基本面因子时如实告警）
```

没有基本面因子时系统输出纯价格模型结果，不生成丰产/减产情景，并明确告警。
