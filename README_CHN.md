# APD

## AI-Assisting Prototype-driven Development

### AI辅助原型驱动开发范式

> 软件不是被编写出来的。
>
> 软件是被生长出来的。

---

# APD 是什么？

APD（AI-Assisting Prototype-driven Development）是一种面向下一代 AI 原生软件开发的工程范式（Paradigm）。

与传统的软件开发流程不同，APD 不将需求直接转换为代码，而是将**原型（Prototype）**视为软件工程中的核心中间载体，并将**拓扑（Topology）**视为软件系统的本质表达形式。

APD 认为：

> 每一个软件产品，都始于人类意图（Intent）。

但意图不应该直接变成代码。

而应该经历如下演化过程：

```text
意图（Intent）
        ↓
认知（Cognition）
        ↓
方案（Solution）
        ↓
原型（Prototype）
        ↓
拓扑（Topology）
        ↓
工程（Engineering）
        ↓
产品（Product）
```

---

# 为什么需要 APD？

当前主流 AI Coding 工作流大多遵循如下模式：

```text
需求
    ↓
Prompt
    ↓
代码生成
```

这种模式虽然高效，但往往会产生：

* 用户体验链路缺失
* 边界场景遗漏
* 前后端设计脱节
* 架构一致性不足
* 后期反复返工
* 工程文档缺失

APD 在编码之前引入了一个新的工程层：

```text
需求
    ↓
三树三土壤
    ↓
解决方案树
    ↓
拓扑矩阵
    ↓
工程映射
    ↓
代码实现
```

APD 的目标不是让 AI 写代码更快。

而是让 AI 在写代码之前，完成更充分、更可靠、更可验证的工程对齐。

---

# APD 的起源

APD 起源于长期的人机协同设计与软件工程实践。

其研究根源来自于：

* UI / UX 设计
* 人机交互（HCI）
* 软件工程
* 产品架构设计
* AI 原生开发模式

在长期实践中，一个现象不断被重复验证：

> 原型不仅仅是视觉稿。

> 原型本身就是一种潜在的软件工程系统。

因此 APD 试图通过 AI 的拓扑推理能力，连接设计思维（Design Thinking）与软件工程（Software Engineering）之间长期存在的断层。

---

# 三树三土壤

APD 的核心理论基础为：

## 三树（Three Trees）

### Requirement Tree（需求树）

负责将人类意图转化为结构化需求。

基础来源：

* 需求工程
* 需求分析
* 行业基准
* 案例研究

---

### Cognition Tree（认知树）

负责将需求转化为领域认知。

基础来源：

* 知识体系
* 行业经验
* 参考案例
* Benchmarks
* Case Studies

---

### Solution Tree（方案树）

负责将认知转化为可执行解决方案。

基础来源：

* 工业实践
* 工程参考
* 生产案例
* 行业标准
* 合理性约束

---

## 三土壤（Three Soils）

每一棵树都必须生长在对应的土壤之中。

土壤包含：

* Basements（基础知识）
* References（参考体系）
* Benchmarks（行业基准）
* Constraints（约束条件）
* Case Studies（案例库）

没有土壤的树，会产生幻觉。

有土壤的树，才能成为工程资产。

---

# APD 工作流

以一个简单需求为例：

```text
开发一个宠物救助平台
```

APD 的执行链路如下：

```text
用户意图
        ↓
需求树
        ↓
认知树
        ↓
方案树
        ↓
拓扑分析
        ↓
拓扑矩阵构建
        ↓
原型生成
        ↓
工程映射
        ↓
代码实现
```

---

# 工程节点（Engineering Nodes）

工程节点是 APD 中最小的工程单元。

例如：

* 按钮
* 输入框
* 表单
* 状态变化
* 页面跳转
* API 请求
* 数据库操作
* 校验规则

如果没有工程节点：

```text
没有节点
      ↓
没有拓扑
      ↓
没有工程映射
      ↓
没有可靠的软件系统
```

工程节点是 APD 的原子结构。

---

# 原型拓扑（Prototype Topology）

在 APD 中：

原型不是视觉稿。

原型是工程系统。

每一个原型都包含：

* 用户体验链路
* 页面关系
* 功能依赖
* 工程节点
* 数据交互点

每一个按钮。

每一次点击。

每一次状态变化。

每一条异常路径。

都必须被显式建模。

---

# 拓扑层（Topology Layers）

传统原型通常停留在页面跳转层面：

```text
欢迎页
    ↓
登录页
    ↓
主页
```

而 APD 会进一步拆解内部关系：

```text
A1 → B2 → C1

A2 → B4 → D3

A5 → C2 → E4
```

每一条链路都是一个独立拓扑层。

这些拓扑层像透明赛璐珞片一样不断叠加。

最终形成系统的完整行为结构。

---

# 三维拓扑矩阵

传统原型是二维的。

APD 引入三维拓扑矩阵模型。

```text
二维原型
      ↓
用户体验层
      ↓
拓扑层
      ↓
三维拓扑矩阵
```

最终得到的软件蓝图，不再是页面集合。

而是一个完整的工程拓扑系统。

---

# Development Balancing

并非所有用户行为都需要访问后端。

因此 APD 将系统划分为：

## 前端拓扑矩阵

例如：

* 页面跳转
* UI状态变化
* 本地交互逻辑
* 动画反馈

---

## 后端拓扑矩阵

例如：

* 登录认证
* 数据查询
* 搜索请求
* 支付处理
* 数据同步

---

## 前后端统一工程矩阵

```text
前端矩阵
      +
后端矩阵
      =
统一工程矩阵
```

这是 AI 真正开始生成工程代码之前的最终对齐层。

---

# Prototype-to-Engineering

当拓扑分析完成后。

APD 将从原型反向推导：

* 前端结构
* 后端服务
* API定义
* 数据库结构
* 状态管理
* 事件链路
* 系统架构

软件系统不再由零散文档拼接而成。

而是由完整拓扑自然推导而来。

---

# APD IDE

APD 的长期目标，是构建专属的 AI 原生开发环境。

未来可能包含：

## APD Cloud

云端协同开发环境。

---

## APD Studio

本地开发环境。

类似：

* VS Code
* PyCharm
* JetBrains

但以原型驱动与拓扑驱动为核心。

---

# 生态系统

未来 APD 可与以下系统协同：

* Figma
* Design Agents
* Engineering Agents
* AI Coding Agents
* CCC
* Doris

以及未来更多 AI 原生开发基础设施。

---

# 研究方向

当前重点研究方向包括：

* 拓扑抽取（Topology Extraction）
* 工程节点发现（Engineering Node Discovery）
* 用户体验路径推理（UX Path Reasoning）
* Development Balancing
* Prototype-to-Code Mapping
* 前后端拓扑对齐
* 多 Agent 工程协作
* AI 原生 IDE 架构
* Topology-driven Development

---

# 学术交流

APD 是一个持续演进中的研究项目（Research Initiative）。

当前主要关注：

* 拓扑驱动软件工程
* AI 原生开发范式
* Prototype-to-Engineering 映射
* 人机协同开发流程
* 下一代软件工程方法论

欢迎来自软件工程、人机交互、设计学、人工智能等领域的学术交流、跨学科合作与产业合作。

**孔昱君（Yujun Kong）**

Stevens Institute of Technology

Email：

* [ykong3@stevens.edu](mailto:ykong3@stevens.edu)
* [kagekong@gmail.com](mailto:kagekong@gmail.com)

---

# APD 哲学

APD 不是一个 Coding Framework。

APD 是一种 Development Paradigm。

APD 不试图替代软件工程。

APD 试图重新对齐软件工程。

---

# 长期愿景

```text
意图
    ↓
认知
    ↓
方案
    ↓
原型
    ↓
拓扑
    ↓
工程
    ↓
产品
```

而 AI 将成为连接这一切的桥梁。

---

# 当前状态

研究阶段（Research Stage）

概念框架构建中（Conceptual Framework）

原型架构设计中（Prototype Architecture Under Construction）

---

# License

MIT License
