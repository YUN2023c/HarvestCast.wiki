# HarvestCast · 农产品中长期价格预测系统

在**播种时点**回答一个问题：6–12 个月后的**收获季**，价格落在哪个区间，涨的概率有多大。

- 预测目标：收获窗口（可跨 2–3 个月）的月度均价
- 覆盖品种：22 个（谷物 / 油脂油料 / 软商品 / 生鲜）
- 运行时依赖：**0 个第三方包**（纯 Python 标准库）
- 输出：价格区间 + 涨跌概率 + 三情景 + 九项经济学逻辑校验

> 免责声明：输出为概率区间，不构成投资建议。详见 [Data-Sources](Data-Sources)。

## 快速开始

```bash
git clone https://github.com/YUN2023c/HarvestCast.git
cd HarvestCast
python -m src.cli init        # 拉取 22 个品种的真实初始行情
python -m src.cli predict --variety corn
python -m src.cli serve       # 打开 http://127.0.0.1:8848
```

Windows 直接双击 `start.bat`：自动定位 Python → 无数据先拉真实行情 → 跑首个预测 → 起服务 → 开浏览器。

## 目录

| 页面 | 内容 |
|---|---|
| [[Quick-Start]] | 首次运行、一键脚本、离线演示 |
| [[Usage]] | 界面各页功能、双模式 LLM 抽取流程 |
| [[CLI-Reference]] | 全部命令与参数 |
| [[Methodology]] | 四层架构、三模型、弹性情景、校验矩阵 |
| [[Data-Sources]] | 数据来源、授权风险、init 行为约定 |
| [[FAQ]] | 常见问题 |
| [[Changelog]] | 版本变更 |

## 链接

- 代码仓库：<https://github.com/YUN2023c/HarvestCast>
- Issue / 反馈：仓库 Issues 页
