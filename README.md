# 深度学习课程作业仓库

郑州经贸学院 人工智能专业 · 深度学习课程实验与作业代码

## 目录结构

```
deep-learning/
├── labs/            # 按周次/实验编号存放实验代码
│   ├── lab01/
│   ├── lab02/
│   ├── lab03/
│   └── lab04/
├── notebooks/       # Jupyter Notebook 形式的探索与演示
├── src/             # 可复用的模型、数据处理、训练脚本
├── reports/         # 实验报告、结果图表
├── requirements.txt # Python 依赖
└── README.md
```

## 环境配置

建议使用 Python 3.9 及以上版本，先建虚拟环境再装依赖：

```bash
python -m venv .venv
source .venv/bin/activate      # Windows 用 .venv\Scripts\activate
pip install -r requirements.txt
```

如果本机没有 GPU，PyTorch 会自动使用 CPU 运行，代码无需改动。

## 实验进度

| 实验 | 主题 | 状态 |
| --- | --- | --- |
| lab01 | 待填写 | 未开始 |
| lab02 | 待填写 | 未开始 |
| lab03 | 待填写 | 未开始 |
| lab04 | 待填写 | 未开始 |

## 说明

- 数据集和模型权重体积较大，不纳入版本管理，请按各实验说明本地下载。
- 每个 `labXX/` 目录下的 `README.md` 写明实验目的、运行方式和结果。
