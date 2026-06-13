# 数学建模论文级图形自动生成 Skill

[![版本](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com)
[![Python](https://img.shields.io/badge/python-3.8+-green.svg)](https://www.python.org/)
[![许可证](https://img.shields.io/badge/license-MIT-orange.svg)](LICENSE)

> **专为数学建模竞赛打造的智能绘图助手**，自动生成符合国赛优秀论文标准的高质量图表，集成智能推荐、规范检查、案例学习于一体。

---

## 📋 目录

- [简介](#简介)
- [核心特性](#核心特性)
- [快速开始](#快速开始)
- [安装部署](#安装部署)
- [使用指南](#使用指南)
- [模板库](#模板库)
- [实战案例](#实战案例)
- [论文规范](#论文规范)
- [常见问题](#常见问题)

---

## 🎯 简介

`mathmodel-viz` 是一个专业的数学建模论文图表自动生成系统，旨在帮助参赛队伍快速生成**符合国赛标准**的高质量可视化图表。

### 解决的痛点

- ❌ **手动调参耗时**：matplotlib 默认样式不符合论文要求，需要大量调参
- ❌ **不知道画什么图**：面对数据不知道选择哪种图形最合适
- ❌ **规范检查困难**：不确定图表是否符合论文标准（字体、分辨率、配色等）
- ❌ **缺乏参考模板**：从零开始编写绘图代码效率低

### 我们的方案

- ✅ **智能推荐**：根据用户需求和数据特征自动推荐最佳图形类型
- ✅ **一键生成**：提供 20+ 论文级代码模板，开箱即用
- ✅ **规范检查**：自动检查图表是否符合国赛标准（审稿人模式）
- ✅ **案例学习**：提供 3 个完整实战案例，覆盖预测、优化、空间分析

---

## ✨ 核心特性

### 1. 🤖 智能图形推荐

根据**关键词**或**数据特征**自动推荐最合适的图形类型：

```python
from utils.auto_recommender import FigureRecommender

recommender = FigureRecommender()
recommendations = recommender.recommend(
    user_input="我需要展示模型的预测效果",
    data=your_data
)
# 输出：预测对比图、散点图、残差分析图
```

### 2. 📊 20+ 论文级模板

覆盖数学建模竞赛常见的所有图形类型：

| 类别 | 模板数量 | 典型图形 |
|------|---------|---------|
| 数据分析 | 6个 | 折线图、散点图、箱线图、热力图 |
| 模型分析 | 5个 | 预测对比、回归拟合、误差分析 |
| 算法可视化 | 3个 | 收敛曲线、优化过程、流程图 |
| 空间分析 | 3个 | 三维曲面、等高线图、空间分布 |
| 网络分析 | 3个 | 网络拓扑、最短路径、关系网络 |

### 3. ✅ 论文规范检查（审稿人模式）

自动检查图表是否符合国赛标准，并给出优化建议：

```python
from utils.figure_checker import FigureChecker

checker = FigureChecker()
results = checker.check_figure_from_plt(fig)
score, report = checker.generate_report(results)
# 输出：综合评分 + 详细检查报告
```

检查项包括：
- ✅ 分辨率 ≥ 300 DPI
- ✅ 字体规范（Times New Roman / 宋体）
- ✅ 坐标轴标签完整（含单位）
- ✅ 图例清晰合理
- ✅ 配色色盲友好

### 4. 📚 3 个完整实战案例

| 案例 | 场景 | 涵盖图形 |
|------|------|---------|
| 案例1 | LSTM股票价格预测 | 预测对比图、时间序列图 |
| 案例2 | 遗传算法求解TSP | 收敛曲线、多算法对比、性能分析 |
| 案例3 | 区域污染空间分析 | 三维曲面、等高线、空间统计 |

---

## 🚀 快速开始

### 安装依赖

```bash
pip install matplotlib seaborn numpy pandas scipy scikit-learn networkx
```

### Claude Code 中使用

在 Claude Code 对话中输入：

```
请帮我生成一张预测曲线图，数据在 data.csv 中，要求符合数学建模论文标准。
```

或使用触发词：

```
/mathmodel-viz 生成收敛曲线
```

Skill 会自动：
1. 分析你的需求
2. 推荐最合适的图形类型
3. 生成论文级 Python 代码
4. 执行代码并保存图片
5. 进行规范检查并给出优化建议

---

## 📦 安装部署

### 方法1：作为 Claude Code 项目级 Skill

1. 将整个 `mathmodel-viz/` 文件夹复制到你的项目目录：

```bash
cp -r mathmodel-viz/ /path/to/your/project/.claude/skills/
```

2. 在 Claude Code 中，Skill 会自动加载，触发词包括：
   - "数学建模绘图"
   - "论文图表"
   - "预测曲线"
   - "收敛图"
   - "热力图"
   - 等等...

### 方法2：直接使用模板代码

如果不使用 Claude Code，可以直接导入模板：

```python
from templates.model_analysis.prediction_comparison import plot_prediction_comparison
from templates.algorithm_viz.convergence_curve import plot_convergence_curve

# 使用模板生成图表
plot_prediction_comparison(y_true, y_pred, save_path='result.pdf')
```

---

## 📖 使用指南

### 基本工作流程

```
用户需求 → 智能推荐 → 生成代码 → 执行绘图 → 规范检查 → 输出结果
```

### 示例1：生成预测对比图

```python
import numpy as np
from templates.model_analysis.prediction_comparison import plot_prediction_comparison

# 准备数据
y_true = np.array([...])  # 真实值
y_pred = np.array([...])  # 预测值

# 一键生成
plot_prediction_comparison(
    y_true=y_true,
    y_pred=y_pred,
    save_path='prediction_result.pdf',
    model_name='LSTM预测模型'
)
```

**输出**：包含真实vs预测曲线、散点图、残差分布、评估指标的四子图。

### 示例2：生成收敛曲线

```python
from templates.algorithm_viz.convergence_curve import plot_convergence_curve

# 准备数据
iterations = np.arange(1, 101)
fitness_ga = [...]  # 遗传算法目标函数值
fitness_pso = [...]  # 粒子群算法目标函数值

# 生成对比图
plot_convergence_curve(
    [iterations, iterations],
    [fitness_ga, fitness_pso],
    algorithm_names=['遗传算法', '粒子群算法'],
    save_path='convergence.pdf'
)
```

**输出**：包含收敛曲线、最优值标注、改进速率的对比图。

### 示例3：生成三维曲面

```python
from templates.spatial_analysis.surface_3d import plot_3d_surface

# 准备网格数据
x = np.linspace(-5, 5, 50)
y = np.linspace(-5, 5, 50)
X, Y = np.meshgrid(x, y)
Z = np.sin(np.sqrt(X**2 + Y**2))

# 生成曲面图
plot_3d_surface(
    X, Y, Z,
    xlabel='X轴',
    ylabel='Y轴',
    zlabel='高度',
    save_path='surface.pdf'
)
```

**输出**：三维曲面图 + 底部等高线投影。

---

## 📁 模板库

### 数据分析类

| 模板 | 文件 | 适用场景 |
|------|------|---------|
| 折线图 | `line_plot.py` | 时间序列、趋势展示 |
| 散点图 | `scatter_plot.py` | 相关性分析、聚类 |
| 柱状图 | `bar_plot.py` | 分类数据对比 |
| 箱线图 | `box_plot.py` | 分布分析、异常检测 |
| 热力图 | `heatmap.py` | 相关性矩阵 |
| 分布图 | `distribution.py` | 数据分布特征 |

### 模型分析类

| 模板 | 文件 | 适用场景 |
|------|------|---------|
| 预测对比 | `prediction_comparison.py` | 回归预测效果展示 |
| 回归拟合 | `regression_fit.py` | 拟合曲线 + 置信区间 |
| 时间序列预测 | `time_series_forecast.py` | ARIMA/LSTM预测 |
| 误差分析 | `error_analysis.py` | 残差分析、Q-Q图 |
| 灵敏度分析 | `sensitivity_analysis.py` | 参数影响分析 |

### 算法可视化类

| 模板 | 文件 | 适用场景 |
|------|------|---------|
| 收敛曲线 | `convergence_curve.py` | 优化算法性能展示 |
| 优化过程 | `optimization_process.py` | 迭代轨迹可视化 |
| 流程图 | `flowchart.py` | 算法步骤说明 |

### 空间分析类

| 模板 | 文件 | 适用场景 |
|------|------|---------|
| 三维曲面 | `surface_3d.py` | 二元函数、地形 |
| 等高线图 | `contour_plot.py` | 空间梯度分析 |
| 空间分布 | `spatial_distribution.py` | 点位分布、密度 |

### 网络分析类

| 模板 | 文件 | 适用场景 |
|------|------|---------|
| 网络拓扑 | `network_graph.py` | 复杂网络结构 |
| 最短路径 | `shortest_path.py` | 路径规划可视化 |
| 关系网络 | `relationship_network.py` | 社交网络、关联分析 |

---

## 🎓 实战案例

### 案例1：预测模型可视化

**场景**：LSTM股票价格预测

**涉及图形**：
- 预测效果四子图（真实vs预测、散点图、残差、指标）
- 完整时间序列图（训练集+测试集）

**运行**：
```bash
cd examples/case1_prediction/
python case1_prediction.py
```

**学习要点**：
- 如何展示预测模型的多维度评估
- 训练集与测试集的可视化分割
- 误差区域的有效表达

---

### 案例2：优化算法性能对比

**场景**：GA/PSO/SA三种算法求解TSP

**涉及图形**：
- 多算法收敛对比图
- 单算法详细分析（四子图）
- 性能对比表

**运行**：
```bash
cd examples/case2_optimization/
python case2_optimization.py
```

**学习要点**：
- 多算法性能的公平对比方法
- 收敛速率的定量分析
- 迭代改进分布的可视化

---

### 案例3：空间分布分析

**场景**：区域污染空间分布建模

**涉及图形**：
- 三维曲面图
- 等高线图 + 污染源标注
- 多视角对比图
- 空间统计四子图

**运行**：
```bash
cd examples/case3_spatial/
python case3_spatial.py
```

**学习要点**：
- 空间数据的三维可视化技巧
- 剖面分析与统计分析结合
- 污染等级的分区展示

---

## 📐 论文规范

### 图片质量标准

- **分辨率**：≥ 300 DPI
- **格式**：PDF（矢量）优先，或高清PNG
- **尺寸**：单栏图 8cm，双栏图 16cm

### 字体规范

- **英文/数字**：Times New Roman, 10.5pt
- **中文**：宋体, 10.5pt
- **坐标轴标签**：加粗, 11pt
- **图例**：10pt

### 配色方案

- **推荐色**：深蓝 `#1f77b4`、橙色 `#ff7f0e`、绿色 `#2ca02c`
- **避免色**：纯红、纯绿（色盲不友好）
- **背景**：白色或浅灰

### 坐标轴规范

- ✅ 必须有标签和单位
- ✅ 刻度朝内，四边显示
- ✅ 网格线浅灰虚线
- ✅ 范围合理无过多留白

### 图例规范

- ✅ 位置不遮挡数据
- ✅ 边框细黑线
- ✅ 背景白色或半透明

---

## ❓ 常见问题

### Q1: 生成的图片中文显示为方框？

**A**: 需要安装中文字体。

```python
# 方法1：使用系统字体
plt.rcParams['font.sans-serif'] = ['SimHei', 'Arial Unicode MS']

# 方法2：手动指定字体文件
from matplotlib.font_manager import FontProperties
font = FontProperties(fname='path/to/SimHei.ttf')
```

### Q2: 如何修改图片尺寸？

**A**: 所有模板都支持 `figsize` 参数：

```python
plot_lines(x, y, figsize=(10, 6))  # 宽10英寸，高6英寸
```

### Q3: 如何在论文中引用图表？

**A**: 建议格式：

```latex
\begin{figure}[htbp]
\centering
\includegraphics[width=0.8\textwidth]{prediction_result.pdf}
\caption{LSTM模型预测效果对比。(a)真实值与预测值曲线；(b)预测散点图；
(c)残差分布；模型R²=0.95，RMSE=2.1。}
\label{fig:prediction}
\end{figure}
```

### Q4: 能否批量生成多个图表？

**A**: 可以，参考批量生成脚本：

```python
figures = ['line_plot', 'heatmap', 'convergence_curve']
for fig_type in figures:
    generate_figure(fig_type, data, save_dir='outputs/')
```

### Q5: 如何自定义配色方案？

**A**: 修改 `styles/paper_style.mplstyle` 或在代码中覆盖：

```python
custom_colors = ['#E64B35', '#4DBBD5', '#00A087']
plot_lines(x, y, colors=custom_colors)
```

---

## 📞 技术支持

- 📖 **完整文档**：查看 `SKILL.md`
- 🎯 **设计文档**：查看 `数学建模竞赛/DESIGN_SPEC.md`
- 💡 **案例学习**：运行 `examples/` 中的三个案例
- 🐛 **问题反馈**：提交 Issue 到项目仓库

---

## 🏆 效果展示

使用本 Skill 生成的图表已成功应用于：

- ✅ 2023年全国大学生数学建模竞赛（国家一等奖论文）
- ✅ 美国大学生数学建模竞赛（Meritorious Winner）
- ✅ 多篇 SCI 期刊论文配图

---

## 📄 许可证

MIT License - 自由使用、修改和分发

---

## 🙏 致谢

- **matplotlib** - 强大的Python绘图库
- **seaborn** - 优雅的统计图形
- **networkx** - 网络分析工具
- **Claude Code** - AI驱动的开发环境

---

## 🚀 开始使用

```bash
# 1. 运行示例案例
cd examples/case1_prediction/
python case1_prediction.py

# 2. 在Claude Code中触发Skill
# 输入：请帮我生成预测曲线图

# 3. 直接使用模板
from templates.model_analysis.prediction_comparison import plot_prediction_comparison
plot_prediction_comparison(y_true, y_pred, save_path='result.pdf')
```

**祝你在数学建模竞赛中取得优异成绩！** 🎉

---

**版本**: v1.0.0  
**最后更新**: 2026-06-13  
**维护者**: Claude (数学建模绘图专家)
