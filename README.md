# 比特币波动率预测

这份 Notebook 使用 Yahoo Finance 的 BTC-USD 日线数据，绘制收盘价，计算对数收益率与 30 日滚动已实现波动率，并构造 7 天后的同口径波动率标签。

## 运行

安装依赖并打开 [`timeseries/demo.ipynb`](timeseries/demo.ipynb)，按顺序运行单元格。下载的行情保存在 Notebook 工作目录下的 `BTC-USD.csv`。

```bash
python -m pip install -r requirements.txt
python -m jupyterlab timeseries/demo.ipynb
```

## 项目范围

现有版本基于找回的本地 Notebook，覆盖行情获取、可视化和预测数据准备。原课程项目还涉及 GARCH 和 LSTM，完整训练代码与实验结果暂未找回。方法参考 [Chi Bui 的比特币波动率预测项目](https://github.com/chibui191/bitcoin_volatility_forecasting)。
