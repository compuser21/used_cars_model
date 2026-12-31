# 二手车价格预测模型

[English](README.md) | **简体中文**

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Library-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458.svg)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Github](https://img.shields.io/badge/API-GitHub-black.svg)
![Machine Learning](https://img.shields.io/badge/Focus-Machine%20Learning-red.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

这是一个使用 **Scikit-learn** 预测二手车价格的机器学习项目。项目涵盖完整的机器学习流程：数据加载、特征工程、模型对比、超参数调优、模型评估和模型持久化。

---

## 项目概述

数据集包含二手车的相关信息，包括：

- 品牌与车型
- 变速箱类型（手动 / 自动）
- 生产年份
- 燃料类型
- 发动机排量（CC）
- 行驶里程
- 车主历史

**目标：** 构建一个回归模型，根据车辆特征预测其价格。

---

## 数据集

- 来源：[Kaggle — Cars India Pre-Owned](https://www.kaggle.com/datasets/mrmars1010/cars-india-pre-owned)
- 本项目使用的文件：`data/cleaned/cars.csv`
- 行：每一行代表一条二手车挂牌信息
- 目标变量：`price`

---

## 项目流程

```
原始 CSV
↓
数据清洗（单独的项目）
↓
特征编码（独热编码）
↓
训练集 / 测试集划分（80 / 20）
↓
特征缩放（StandardScaler）
↓
模型训练与对比
↓
超参数调优（GridSearchCV）
↓
最终评估
↓
特征重要性分析
↓
保存模型（joblib）
```

---

## 模型对比

| 模型 | R²（测试集） |
|------|--------------|
| 线性回归（Linear Regression） | 0.79 |
| Lasso 回归 | 0.78 |
| 岭回归（Ridge） | 0.78 |
| 决策树回归 | 0.81 |
| K 近邻（KNN） | 0.80 |
| 随机森林回归 | 0.89 |
| 梯度提升（默认参数） | 0.86 |
| **梯度提升（调优后）** | **0.897** |

**最佳模型：** 经 GridSearchCV 调优的 `GradientBoostingRegressor`。

找到的最佳超参数：

```
learning_rate = 0.05
max_depth = 4
min_samples_leaf = 1
min_samples_split = 2
n_estimators = 500
subsample = 0.8
```

---

## 评估指标

最终模型使用以下指标进行评估：

- **MSE**：均方误差
- **MAE**：平均绝对误差
- **RMSE**：均方根误差
- **R²**：决定系数

---

## 特征重要性

影响汽车价格的主要特征：

1. `engine_capacity(CC)`
2. `make_year`
3. `km_driven`
4. `brand_Maruti`
5. `brand_KIA`

这与直觉相符：车龄越新、排量越大、里程越少的汽车，价格往往越高。

---

## 可视化概览

Notebook 中包含：

- 预测价格与真实价格散点图
- 残差图
- 特征重要性条形图

这些图表有助于评估模型的表现，并发现模型在哪些地方存在误差。

---

## 项目结构

```
used_cars_ml/
│
├── data/
│   ├── raw/
│   └── cleaned/
│       └── cars.csv
│
├── models/
│   └── best_model.pkl
│
├── notebooks/
│   └── model.ipynb
│
├── graphics/
│
├── README.md
└── requirements.txt
```

---

## 环境依赖

安装依赖：

```
pip install -r requirements.txt
```

主要使用的库：

- numpy
- pandas
- scikit-learn
- matplotlib
- joblib

## 运行方法

克隆仓库：

```
git clone https://github.com/compuser21/used_cars_ml.git
cd used_cars_ml
```

安装依赖：

```
pip install -r requirements.txt
```

打开 Notebook：

```
jupyter notebook notebooks/model.ipynb
```

按顺序运行各单元格。

---

## 主要收获

- 在同一数据集上对比了多种回归模型。
- 使用交叉验证公平地选择最佳模型。
- 应用 GridSearchCV 对梯度提升模型进行调优。
- 利用特征重要性解释模型。
- 使用 joblib 保存最终模型以便复用。

---

## 未来改进

- 增加更多特征（燃料类型、保险、保养记录）。
- 尝试 XGBoost / LightGBM 以获得更好的性能。
- 对价格做对数变换，以处理偏态分布。
- 使用 Flask 或 Streamlit 部署模型。

---

## 可视化结果

以下图表有助于评估模型性能，并了解哪些特征主导了预测结果。

### 1. 预测价格与真实价格

靠近红色对角线的点表示预测较为准确。大多数点聚集在该线附近，说明模型较好地捕捉到了价格的总体趋势。

![预测价格与真实价格](graphics/predicted_vs_true.png)

---

### 2. 残差图

残差 = 真实价格 − 预测价格。

好的模型，其残差应在 0 附近随机分布。如果出现明显的规律，则说明模型遗漏了数据中的某些信息。

![残差图](graphics/residual_plot.png)

---

### 3. 特征重要性

下面的条形图展示了对模型预测贡献最大的特征。

主要特征：

- `engine_capacity(CC)`
- `make_year`
- `km_driven`
- `brand_Maruti`
- `brand_KIA`

![特征重要性](graphics/feature_importance.png)

---

## 作者

- 李炤（compuser21）
- 志向：数据分析师 / 机器学习工程师
- 专注领域：数据分析、机器学习及实际数据项目
- [GitHub：@compuser21](https://github.com/compuser21)
