# 线性代数与数据学习笔记 · Linear Algebra and Learning from Data

**中文** | [English](README.en.md)

Gilbert Strang《Linear Algebra and Learning from Data》（Wellesley-Cambridge Press, 2019）的读书笔记，包括每节要点、推导、Python 实现和个人思考。

> 笔记正在持续更新中，下表列出全书七个部分及其各节。

## 内容

| 部分 | 主题 | 各节 | 状态 |
| --- | --- | --- | --- |
| I | Highlights of Linear Algebra · 线性代数要点 | I.1 用 A 的列计算 Ax；I.2 矩阵乘法 AB；I.3 四个基本子空间；I.4 消元与 A = LU；I.5 正交矩阵与子空间；I.6 特征值与特征向量；I.7 对称正定矩阵；I.8 奇异值与 SVD；I.9 主成分与最佳低秩近似；I.10 Rayleigh 商与广义特征值；I.11 向量、函数与矩阵的范数；I.12 矩阵与张量分解：非负与稀疏 | 计划中 |
| II | Computations with Large Matrices · 大矩阵计算 | II.1 数值线性代数；II.2 最小二乘的四种解法；II.3 列空间的三组基；II.4 随机化线性代数 | 计划中 |
| III | Low Rank and Compressed Sensing · 低秩与压缩感知 | III.1 A 的变化引起的 A⁻¹ 变化；III.2 特征值交错与低秩信号；III.3 快速衰减的奇异值；III.4 ℓ2 + ℓ1 的分裂算法；III.5 压缩感知与矩阵补全 | 计划中 |
| IV | Special Matrices · 特殊矩阵 | IV.1 离散与连续 Fourier 变换；IV.2 移位矩阵与循环矩阵；IV.3 Kronecker 积；IV.4 由 Kronecker 和得到的正弦与余弦变换；IV.5 Toeplitz 矩阵与平移不变滤波器；IV.6 图、Laplacian 与 Kirchhoff 定律；IV.7 谱聚类与 k-means；IV.8 秩一矩阵补全；IV.9 正交 Procrustes 问题；IV.10 距离矩阵 | 计划中 |
| V | Probability and Statistics · 概率与统计 | V.1 均值、方差与概率；V.2 概率分布；V.3 矩、累积量与统计不等式；V.4 协方差矩阵与联合概率；V.5 多元高斯与加权最小二乘；V.6 Markov 链 | 计划中 |
| VI | Optimization · 优化 | VI.1 极小问题：凸性与 Newton 法；VI.2 Lagrange 乘子；VI.3 线性规划、博弈论与对偶；VI.4 梯度下降；VI.5 随机梯度下降与 ADAM | 计划中 |
| VII | Learning from Data · 从数据中学习 | VII.1 深度神经网络的构造；VII.2 卷积神经网络；VII.3 反向传播与链式法则；VII.4 超参数；VII.5 机器学习概览 | 计划中 |

## 每节计划包含

- 本节要点
- 核心思想：直觉、公式和几何解释
- 关键推导
- Python / NumPy 实现
- 与遥感和空间数据的联系（如高光谱数据的低秩结构）
- 个人思考与疑问

## 参考资料

- 教材官网：https://math.mit.edu/~gs/learningfromdata/
- MIT 18.065 课程视频（MIT OpenCourseWare）：https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/

这是个人读书笔记，用自己的话整理，不隶属于原书作者或出版方。原书内容的版权归原作者所有。欢迎提 issue 指出错误。

## 许可证

本仓库的笔记内容采用[知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)发布：可以自由转载、改编，也可以用于商业用途，但需要注明作者、附上本仓库链接，并说明是否做了修改。
