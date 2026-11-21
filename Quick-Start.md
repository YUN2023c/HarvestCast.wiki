# 快速开始

## 环境要求

- Python ≥ 3.9（无需 `pip install` 任何包即可跑完整链路）
- Windows 可直接双击 `start.bat`

## 首次运行（三条命令）

```bash
python -m src.cli init                      # 拉取 22 个品种的真实初始行情（新浪日线，约 1–3 分钟）
python -m src.cli predict --variety corn    # 训练 + 回测 + 预测
python -m src.cli serve                     # http://127.0.0.1:8848
```

`init` 的详细行为见 [Data-Sources](Data-Sources)。

## Windows 一键脚本

双击根目录 **`start.bat`**（纯 ASCII）：

1. 定位 `python` / `py -3`
2. 没有行情数据时先自动拉取（拉不到就停下报错，不塞假数据）
3. 跑一次首个可用品种的预测
4. 最小化窗口起服务（日志 `logs/server.log`）
5. 端口就绪后自动打开浏览器

服务已在运行时再次双击只会打开界面。`HC_NO_BROWSER=1` 可只起服务不弹浏览器。

## 完全离线

```bash
python -m src.cli init --allow-demo    # 显式生成合成数据（仅演示，禁止真实决策）
```

合成数据在界面里会标注 `source: demo`。

## 可选加速包

```bash
pip install -r requirements-optional.txt
```

statsmodels（完整 SARIMAX 对照）、LightGBM（GBM 后端）、AKShare（备用行情通道）。缺失时自动回退内置实现。

## 验证安装

```bash
python -m src.cli selftest    # 42 项单元测试
```
