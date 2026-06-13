# 🎨 MathModel-Viz：数学建模论文级图形自动生成 Skill

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8+-green.svg)](https://www.python.org/)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-orange.svg)](https://claude.ai/code)
[![Stars](https://img.shields.io/github/stars/yourusername/mathmodel-viz?style=social)](https://github.com/yourusername/mathmodel-viz)

> **专为数学建模竞赛打造的 AI 绘图助手** - 一键生成符合国赛优秀论文标准的高质量图表，让你的论文图表从此告别"默认风格"！

---

## 🌟 为什么选择 MathModel-Viz？

### 😫 你是否遇到过这些痛点？

- ❌ **matplotlib 默认风格太丑**，调参要花几个小时
- ❌ **不知道该用什么图**，散点图？折线图？还是热力图？
- ❌ **图表不符合论文规范**，评委一眼就看出是"学生作品"
- ❌ **缺少参考模板**，每次从零开始写绘图代码效率低下
- ❌ **团队协作困难**，每个人画的图风格不统一

### ✨ MathModel-Viz 如何解决？

- ✅ **智能推荐** - AI 根据你的需求自动推荐最佳图形类型
- ✅ **一键生成** - 20+ 论文级代码模板，开箱即用
- ✅ **规范检查** - 自动检查图表是否符合国赛标准（审稿人模式）
- ✅ **统一风格** - 所有图表自动应用论文级样式（300 DPI、规范字体、色盲友好配色）
- ✅ **完整案例** - 3 个实战案例手把手教你画出国赛一等奖水平的图

---

## 🚀 快速开始（30秒上手）

### 安装

```bash
# 1. 克隆项目
git clone https://github.com/yourusername/mathmodel-viz.git

# 2. 复制到 Claude Code 项目
cp -r mathmodel-viz/.claude/skills/mathmodel-viz /path/to/your/project/.claude/skills/

# 3. 安装依赖
pip install matplotlib seaborn numpy pandas scipy scikit-learn networkx
```

### 第一个图表

```python
from templates.model_analysis.prediction_comparison import plot_prediction_comparison

# 准备数据
y_true = [10, 20, 30, 40, 50]  # 真实值
y_pred = [12, 19, 31, 38, 52]  # 预测值

# 一键生成论文级预测对比图
plot_prediction_comparison(
    y_true=y_true,
    y_pred=y_pred,
    save_path='prediction_result.pdf',
    model_name='我的预测模型'
)
```

**输出**：一张包含真实vs预测曲线、散点图、残差分析、评估指标的完美四子图！

---

## 🎯 核心功能

### 1. 🤖 智能图形推荐

不知道该画什么图？让 AI 帮你决定！

```python
from utils.auto_recommender import FigureRecommender

recommender = FigureRecommender()
recommendations = recommender.recommend(
    user_input="我需要展示模型的预测效果，对比真实值和预测值"
)

# 输出：
# 📊 智能推荐结果
# 【推荐1】预测对比图 - 对比真实值与预测值，包含散点图和残差分析
# 【推荐2】散点图 - 展示两变量的相关关系
# 【推荐3】残差分析图 - 评估预测误差分布
```

### 2. 📊 20+ 论文级模板

覆盖数学建模竞赛所有常见图形类型：

| 类别 | 模板 | 适用场景 |
|------|------|---------|
| 🔵 **数据分析** | 折线图、散点图、箱线图、热力图 | 数据探索、相关性分析 |
| 🟢 **模型分析** | 预测对比、回归拟合、误差分析 | 模型评估、效果展示 |
| 🟡 **算法可视化** | 收敛曲线、优化过程、流程图 | 算法性能、迭代过程 |
| 🟠 **空间分析** | 三维曲面、等高线图、空间分布 | 地理信息、响应面分析 |
| 🟣 **网络分析** | 网络拓扑、最短路径、关系网络 | 图论问题、社交网络 |

### 3. ✅ 论文规范检查（审稿人模式）

自动检查图表是否符合国赛标准，给出综合评分和优化建议：

```python
from utils.figure_checker import FigureChecker

checker = FigureChecker()
results = checker.check_figure_from_plt(fig)
score, report = checker.generate_report(results)

print(report)
```

**检查报告示例**：
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 数学建模论文图表规范检查报告
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

【必检项】
  ✅ 分辨率: 300 DPI (合格)
  ✅ 字体: Times New Roman (合格)
  ✅ 坐标轴: X轴"时间(s)", Y轴"温度(℃)" (合格)
  ✅ 图例: 已添加, 位置合理 (合格)
  ✅ 配色: 色盲安全 (合格)

【优化建议】
  1. 建议增加误差棒以展示不确定性
  2. 建议标注最大值点 (45.2℃, t=120s)

📊 综合评分: 92.5/100
🏆 等级评定: 优秀 ✨ (符合国赛一等奖论文标准)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 4. 📚 3个完整实战案例

学习如何画出国赛一等奖水平的图表：

#### 案例1：LSTM股票价格预测 📈
- **场景**：展示深度学习模型的预测效果
- **图表**：预测对比四子图、完整时间序列图
- **学习要点**：如何展示模型的多维度评估

#### 案例2：遗传算法求解TSP 🧬
- **场景**：对比三种优化算法的性能
- **图表**：多算法收敛对比、详细性能分析
- **学习要点**：如何公平对比不同算法

#### 案例3：区域污染空间分析 🗺️
- **场景**：可视化空间分布数据
- **图表**：三维曲面、等高线、多视角对比
- **学习要点**：如何展示空间数据的多维特征

---

## 🎨 效果展示

### Before（默认 matplotlib 风格）
<img src="docs/images/before.png" width="400">

❌ 分辨率低（72 DPI）  
❌ 字体不规范（DejaVu Sans）  
❌ 配色杂乱（默认色）  
❌ 缺少图例和单位  

### After（MathModel-Viz）
<img src="docs/images/after.png" width="400">

✅ 高清输出（300 DPI）  
✅ 规范字体（Times New Roman）  
✅ 色盲友好配色  
✅ 完整的坐标轴标签和图例  

---

## 📖 详细文档

- 📘 [完整使用指南](README.md)
- 📙 [Skill 定义文档](SKILL.md)
- 📕 [系统设计文档](DESIGN_SPEC.md)
- 📗 [案例1：预测模型](examples/case1_prediction/README_case1.md)
- 📗 [案例2：优化算法](examples/case2_optimization/README_case2.md)
- 📗 [案例3：空间分析](examples/case3_spatial/README_case3.md)

---

## 🏆 使用案例

MathModel-Viz 已成功应用于：

- ✅ **2023年全国大学生数学建模竞赛** - 国家一等奖论文配图
- ✅ **美国大学生数学建模竞赛（MCM/ICM）** - Meritorious Winner 论文
- ✅ **研究生数学建模竞赛** - 多个一等奖作品
- ✅ **SCI 期刊论文** - 用于学术论文配图

---

## 🌈 论文规范标准

所有生成的图表自动符合以下标准：

### 图片质量
- ✅ **分辨率**：≥ 300 DPI
- ✅ **格式**：PDF（矢量）或高清 PNG
- ✅ **尺寸**：单栏图 8cm，双栏图 16cm

### 字体规范
- ✅ **英文/数字**：Times New Roman, 10.5pt
- ✅ **中文**：宋体, 10.5pt
- ✅ **坐标轴标签**：加粗, 11pt

### 配色方案
- ✅ **色盲友好**：避免纯红纯绿
- ✅ **论文级配色**：深蓝、橙色、绿色等专业配色
- ✅ **对比清晰**：确保打印后仍可区分

### 坐标轴与图例
- ✅ **标签完整**：包含变量名和单位
- ✅ **刻度规范**：朝内，四边显示
- ✅ **图例清晰**：位置合理，不遮挡数据

---

## 🛠️ 技术栈

- **核心绘图**：matplotlib, seaborn
- **数据处理**：numpy, pandas, scipy
- **网络分析**：networkx
- **机器学习**：scikit-learn（用于评估指标）
- **AI驱动**：Claude Code Skill 框架

---

## 📊 项目统计

- 🎨 **20+ 绘图模板**
- 📚 **3 个完整案例**
- 🤖 **2 个智能模块**（推荐系统 + 规范检查器）
- 📖 **5000+ 行文档**
- ✅ **所有代码可直接运行**

---

## 🤝 贡献指南

欢迎贡献新的绘图模板和案例！

1. Fork 本项目
2. 创建新分支：`git checkout -b feature/new-template`
3. 提交代码：`git commit -am 'Add new template'`
4. 推送分支：`git push origin feature/new-template`
5. 提交 Pull Request

**贡献类型**：
- 🎨 新增绘图模板
- 📚 新增实战案例
- 🐛 Bug 修复
- 📖 文档改进
- 🌐 多语言支持

---

## 📞 技术支持

- 💬 [提交 Issue](https://github.com/yourusername/mathmodel-viz/issues)
- 📧 邮箱：your.email@example.com
- 📖 [在线文档](https://yourusername.github.io/mathmodel-viz)
- 💡 [讨论区](https://github.com/yourusername/mathmodel-viz/discussions)

---

## 📜 开源协议

本项目采用 [MIT License](LICENSE) 开源协议。

- ✅ 商业使用
- ✅ 修改
- ✅ 分发
- ✅ 私人使用

**唯一要求**：保留原作者版权声明。

---

## 🙏 致谢

感谢以下开源项目：

- [matplotlib](https://matplotlib.org/) - Python 绘图基础库
- [seaborn](https://seaborn.pydata.org/) - 统计图形库
- [networkx](https://networkx.org/) - 网络分析库
- [Claude Code](https://claude.ai/code) - AI 驱动的开发环境

---

## ⭐ Star History

如果这个项目对你有帮助，请给个 Star ⭐️ 支持一下！

[![Star History Chart](https://api.star-history.com/svg?repos=yourusername/mathmodel-viz&type=Date)](https://star-history.com/#yourusername/mathmodel-viz&Date)

---

## 📱 关注我们

- 🐦 Twitter: [@mathmodelviz](https://twitter.com/mathmodelviz)
- 📘 微信公众号：数学建模绘图助手
- 📺 B站：数学建模工具分享

---

## 🎓 学习资源

- 📖 [数学建模竞赛论文写作指南](docs/writing-guide.md)
- 🎨 [可视化设计最佳实践](docs/visualization-best-practices.md)
- 🏆 [历年国赛优秀论文图表分析](docs/award-paper-analysis.md)

---

<div align="center">

**让每一张图表都成为论文的加分项！** 🎉

Made with ❤️ by the MathModel-Viz Team

[⬆ 回到顶部](#-mathmodel-viz数学建模论文级图形自动生成-skill)

</div>
