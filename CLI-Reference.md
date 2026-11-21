# CLI 参考

| 命令 | 作用 | 常用参数 |
|---|---|---|
| `init` | **首次必跑**：拉取初始行情 | `--variety corn,sugar`（默认 all）· `--min-months 60` · `--force` · `--horizon 12` · `--allow-demo` |
| `demo` | 生成合成演示数据 | `--variety` · `--years 10` · `--seed` |
| `ingest` | 兼容命令，等于 init 单品种 | `--variety`（必填）· `--source auto/sina/akshare/demo` |
| `predict` | 训练 + 回测 + 预测并落盘 | `--variety`（必填）· `--origins 8` · `--horizon 0` · `--no-backtest` |
| `predict-all` | 全品种批量预测 | `--origins` · `--no-backtest` |
| `prompt` | 导出结构化调研提示词 | `--variety` · `--as-of` |
| `extract` | 回填手工模式 JSON | `--variety` · `--json-file` / `--json-text` |
| `api` | API 自动模式抽取 | `--variety` · `--as-of` |
| `serve` | 启动本地界面 | `--host 127.0.0.1` · `--port 8848` |
| `selftest` | 运行单元测试 | — |

## 典型组合

```bash
python -m src.cli init --variety corn,sugar       # 只补指定品种
python -m src.cli init --force                    # 已有数据也重拉
python -m src.cli predict --variety corn --origins 12   # 更多回测起点，更稳更慢
python -m src.cli predict-all                     # 22 品种批量（跳过无数据品种）
```

## 输出文件

| 路径 | 内容 |
|---|---|
| `data/market/<id>.csv` | 月度行情（close / far_close） |
| `data/market/_meta.json` | 数据来源、合约、抓取时间 |
| `data/fundamentals/<id>.csv` | 基本面因子长表 |
| `data/output/forecast_<id>.json` | 预测全量结果（界面只读不计算） |
| `data/output/audit.log` | 每次写入的审计记录 |
