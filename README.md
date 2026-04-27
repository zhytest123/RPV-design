# 超临界水冷堆压力容器设计

本仓库整理了一套围绕超临界水冷堆反应堆压力容器的课程设计资料，内容包括总体方案、局部结构图纸以及设计说明摘要。项目以 `SA508 Gr.4N Cl.1` 为主要材料对象，围绕压力容器顶盖区、堆芯区筒体、下封头和接管区开展初步结构设计与补强计算。

## 项目内容

- 反应堆压力容器总体结构方案
- 顶盖区及布孔设计
- 堆芯区筒体与下封头设计
- 进口接管、出口接管、DVI 接管及局部补强图纸
- 设计输入参数、材料选型和阶段性计算结果摘要

## 设计概览

该方案以超临界水冷堆（SCWR）压力容器为对象，参考成熟的“筒体 + 顶盖”结构思路，结合四进二出环路布置，对主要受压边界部件进行了尺寸初算。设计说明中给出了顶盖区、下筒体区和接管区的常规公式法计算结果，并对典型开孔区域进行了补强校核。

主要输入参数包括：

- 设计压力：`27.5 MPa`
- 主腔室设计温度：`350 C`
- 出口接管设计温度：`550 C`
- 压力容器内径：`4855 mm`
- 给水入口管嘴内径：`460 mm`
- 蒸汽出口管嘴内径：`690 mm`
- 设计寿命：`60 年`

## 图纸预览

### 总体结构

![总体设计预览](assets/images/overall-design.png)

### 接管区与补强

![接管区与补强预览](assets/images/nozzle-reinforcement.png)

### 堆芯区筒体与下封头

![堆芯区筒体与下封头预览](assets/images/core-shell-bottom-head.png)

### 顶盖区及布孔

![顶盖区及布孔预览](assets/images/top-head-layout.png)

## 仓库结构

```text
.
├── assets/
│   └── images/          # 预览图
├── docs/
│   ├── design-summary.md
│   └── document-note.md
├── drawings/
│   ├── concept/         # 初版总图
│   ├── detail/          # 细化 CAD 图纸
│   └── README.md
└── README.md
```

## 说明文档

- [docs/design-summary.md](docs/design-summary.md)：设计背景、输入参数、结构方案与初步结果摘要
- [drawings/README.md](drawings/README.md)：图纸目录说明
- [docs/document-note.md](docs/document-note.md)：公开说明书整理方式
