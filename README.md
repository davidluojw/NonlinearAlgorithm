# 非线性有限元方法研究与实现

## 项目概述

本项目专注于**非线性偏微分方程的有限元数值求解**，实现了多种高级非线性求解算法，应用于材料非线性热传导问题和几何非线性结构力学问题。项目采用 MATLAB 开发，包含完整的有限元框架实现。

---

## 子项目一：一维非线性热传导问题求解器

### 问题描述
求解具有材料非线性的稳态热传导方程：
$$-\frac{d}{dx}\left(\kappa(u)\frac{du}{dx}\right) = f(x)$$

其中热导率 $\kappa(u) = 1 + u^2$ 依赖于温度，构成材料非线性问题。

### 核心贡献

#### 1. 多种非线性求解器实现
- **标准 Newton-Raphson 方法**：完整实现切线刚度矩阵的组装与迭代求解
- **改进 Newton-Raphson 方法**：采用固定刚度矩阵策略，减少计算开销
- **BFGS 拟牛顿法**：避免每次迭代重新计算 Jacobian，通过低秩更新逼近 Hessian
- **线搜索技术**：结合回溯线搜索（Backtracking Line Search）保证全局收敛性

#### 2. 有限元核心组件
```matlab
% 刚度矩阵组装（考虑材料非线性）
K = AssemblyK(pp, n_eq, n_en, nqp, qp, wq, IEN, ID, nElem, uh, x_coor, fun_kappa, fun_dkappa);

% 非线性热导率函数
fun_kappa  = @(u) 1 + u*u;      % 热导率
fun_dkappa = @(u) 2*u;          % 对温度的导数
```

#### 3. 算法优化亮点
- **BFGS + Line Search 组合**：实现适用于大规模问题的内存高效拟牛顿法
- **自适应收敛准则**：基于相对残差范数的动态收敛判断
- **高阶多项式形函数**：支持任意阶次的 Lagrange 插值

### 技术栈
- MATLAB
- 稀疏矩阵运算 (`sparse`)
- 高斯数值积分
- 有限元变分原理

---

## 子项目二：二维伯努利-欧拉梁非线性分析

### 问题描述
模拟直角框架结构的**屈曲和后屈曲行为**（Snap-through Buckling），考虑：
- 几何非线性（大位移、大转动）
- 轴向变形与弯曲变形的耦合
- Updated Lagrangian 格式

### 核心贡献

#### 1. 弧长法（Arc-Length Method）完整实现
这是项目最核心的算法创新，能够：
- **追踪平衡路径的极限点**（Limit Points）
- **穿越屈曲后路径**（Post-buckling Path）
- **自动调整荷载步长**，确保收敛

```matlab
% 弧长约束方程（Cylindrical Arc-Length）
a = q_bar' * q_bar;
b = q_bar' * (Deltad_bar + deltad);
c = Deltad_bar' * (Deltad_bar + 2 * deltad);
s_iter = sign(deltad' * q_bar);
Deltalambda = -b/a + s_iter * sqrt((b/a)^2 - c/a);
```

#### 2. 广义刚度参数（GSP）控制
```matlab
% Generalized Stiffness Parameter 用于自动切换荷载方向
GSP = n2 / (q_bar_n' * q_bar);
if GSP < 0
    s = -s;  % 荷载方向反转
end
```

#### 3. 二阶欧拉-伯努利梁单元
- **6自由度单元**：$[u_1, w_1, \theta_1, u_2, w_2, \theta_2]^T$
- **切线刚度矩阵**：$K_T = K_E + K_G$（弹性刚度 + 几何刚度）
- **Updated Lagrangian 格式**：以当前构型为参考更新内力

```matlab
% 切线刚度矩阵组装
[KT, Elem] = AssemblyK_SecondOrder(Model, Geometry, Solver, Elem, Elem_n, disp, disp_n);
```

#### 4. 刚体转动分离技术
准确分离变形转动与刚体转动，避免虚假应变：
```matlab
% 刚体转动增量
rbr = elemRigidRot(Elem_n(ee), disp, disp_n);

% 变形转动（相对于当前构型）
r1 = deltadisp(Elem_n(ee).Node1.dof(3)) - rbr;
r2 = deltadisp(Elem_n(ee).Node2.dof(3)) - rbr;
```

### 数值案例：Lee 框架屈曲分析
- **几何参数**：L = 120 in, 直角框架
- **材料参数**：E = 7.2×10⁶ psi, I = 2 in⁴, A = 6 in²
- **荷载**：顶端竖向集中力 F = -40000 lb
- **结果**：成功捕捉荷载-位移曲线的下降段（Snap-through 行为）

---

## 项目亮点总结

| 维度 | 亮点 |
|------|------|
| **算法深度** | 实现 Newton-Raphson、Modified NR、BFGS、Arc-Length 等多种非线性求解器 |
| **工程应用** | 成功模拟结构屈曲、后屈曲等复杂力学行为 |
| **代码质量** | 模块化设计，清晰的物理-数学分离（Model/Geometry/BC/Solver） |
| **数值精度** | 采用高斯积分、稀疏矩阵、自适应步长控制 |
| **可视化** | 完整的变形前后对比、荷载-位移曲线、迭代收敛历史 |

---

## 主要技术成果

1. **算法创新**：将 BFGS 与线搜索结合，显著提升非线性热传导问题的收敛效率
2. **弧长法实现**：完整的球面/柱面弧长约束实现，支持荷载极限点穿越
3. **有限元框架**：可扩展的 FEM 架构，支持任意阶次单元和多种本构模型
4. **验证与确认**：与解析解对比，数值结果精度达 $10^{-8}$ 量级

---

## 应用价值

- **学术研究**：为非线性固体力学教学提供完整的 MATLAB 实现范例
- **工程实践**：可扩展至桥梁、建筑结构的稳定性分析
- **算法研究**：可作为更复杂问题（材料+几何双重非线性）的基础框架

---

## 相关文件统计

```
项目一（热传导）：
- 核心求解器：8 个 .m 文件
- 驱动脚本：5 个 .m 文件
- 可视化脚本：5 个 .m 文件
- 结果图像：30+ 张收敛曲线与解对比图

项目二（梁分析）：
- 核心求解器：12 个 .m 文件
- 驱动脚本：4 个 .m 文件
- 单元/材料例程：8 个 .m 文件
- 结果图像：10+ 张变形图与荷载-位移曲线
```

---

*本项目展示了从基础有限元理论到高级非线性算法的完整实现能力，体现了扎实的计算力学功底和编程技能。*
