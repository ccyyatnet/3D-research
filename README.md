# 3D-Research

> 3D AIGC 研究进展追踪与论文深度解读 —— 门户导航 + 前沿论文合集 + 单篇论文深度解读 + 主题调研报告。

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-online-brightgreen?logo=github)](https://ccyyatnet.github.io/3D-research/)
[![Papers](https://img.shields.io/badge/%E8%AE%BA%E6%96%87%E5%90%88%E9%9B%86-617%20%E7%AF%87-blue)](https://ccyyatnet.github.io/3D-research/3d-generation-2026/)
[![Deep dives](https://img.shields.io/badge/%E6%B7%B1%E5%BA%A6%E8%A7%A3%E8%AF%BB-18%20%E7%AF%87-purple)](https://ccyyatnet.github.io/3D-research/)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

**在线阅读：[https://ccyyatnet.github.io/3D-research/](https://ccyyatnet.github.io/3D-research/)**

---

## 📌 站点现状

| 项 | 现状 |
|---|---|
| 在线页面 | **25 个** HTML 页面（1 门户 + 18 单篇解读 + 4 主题/合集 + 2 附属页） |
| 前沿追踪合集 | **617 篇**论文，5 个方向，按 arXiv v1 提交日归月，更新至 **2026-11-30** |
| 深度解读 | **18 篇**单篇精读；其中 **16 篇**在合集页标为淡绿卡，可整卡跳转 |
| 门户结构 | 4 张常驻卡（合集 / 主题调研）+ 18 张单篇解读卡（默认折叠）+ 3 个最新解读快捷入口 |
| 最后更新 | 2026-12-15 |

<details>
<summary>📚 站点结构与实现细节（维护者视角，点此展开）</summary>

- **门户 `docs/index.html`**：常驻 4 张合集/调研卡；单篇解读卡收进可折叠 `<details>`，纯 CSS 实现展开/收起；`最新解读` 给出最近上线的 3 篇快捷入口。
- **前沿追踪合集 `3d-generation-2026/`**：617 篇论文按 `unified`（统一多模态 28）/ `t2i`（文图生 3D 127）/ `ff`（Feed-forward 3DGS 重建 241）/ `scene`（场景与世界生成 100）/ `part`（部件纹理 121）分五组；每组用**月份滑动台**（chip + 箭头 + 拖拽/触摸 + 方向键）逐月浏览，最新月为 2026-11（194 篇）。淡绿卡片 = 站内有对应专题页，整卡可点、键盘可达；评分与短评存本机 `localStorage`。
- **单篇深度解读页**：统一版式 `nav sticky + hero + 9 个 section + footer`，含结论先行、方法契约与公式、论文原表完整数值、Chart.js 图表、重绘 SVG、消融读法、局限与机会点、参数契约表；论文观点与本站判断明确分开标注。
- **主题调研页**：透明材质表示形式、PBR 材质论文与 glTF 通道覆盖检查、原生 3D 纹理生成研究资料（外部引入页，含 19 张内嵌论文原图）。
- **技术栈与部署**：纯静态 HTML + CSS + 原生 JS，图表用 Chart.js 4.4.1（CDN），无构建步骤；`docs/` 为 GitHub Pages 源，`main` 分支 push 后自动发布，线上 URL 省略 `docs/` 前缀。

</details>

## 📖 单篇论文深度解读（18 篇）

| 上线 | 论文 / 主题 | arXiv | 页面 | 一句话看点 |
|---|---|---|---|---|
| 2026-08-06 | Hunyuan3D-Buffalo 1.0 | [2608.02711v1](https://arxiv.org/abs/2608.02711v1) | [buffalo](https://ccyyatnet.github.io/3D-research/buffalo/) | 87M 语料 + Nano3D-v2 数据引擎，单架构统一理解/生成/编辑/部件 |
| 2026-08-06 | TRELLIS 2 | [2512.14692v1](https://arxiv.org/abs/2512.14692v1) | [trellis2](https://ccyyatnet.github.io/3D-research/trellis2/) | O-Voxel 任意拓扑 + PBR 含透明度，SC-VAE 16× 压缩 |
| 2026-08-06 | EditFlow3D | [2608.03179v1](https://arxiv.org/abs/2608.03179v1) | [editflow3d](https://ccyyatnet.github.io/3D-research/editflow3d/) | 轨迹保持的免训练局部编辑，EditFlow-Bench PSNR 36.53 |
| 2026-08-31 | Luce | [2608.23943v1](https://arxiv.org/abs/2608.23943v1) | [luce](https://ccyyatnet.github.io/3D-research/luce/) | 可重光照 PBR 高斯 3D 资产，Toys4K FID ↓28% |
| 2026-09-08 | Line Primitives IR | [2609.00625v1](https://arxiv.org/abs/2609.00625v1) | [line-primitives](https://ccyyatnet.github.io/3D-research/line-primitives/) | 用不透明线段重建毛发，每基元仅 3.59 个几何参数 |
| 2026-10-09 | UltraTex | [2609.23169v1](https://arxiv.org/abs/2609.23169v1) | [ultratex](https://ccyyatnet.github.io/3D-research/ultratex/) | 多视图扩散纹理生成推到 2048²，Shaded LPIPS ↓40% |
| 2026-10-09 | HKTex | [2609.07557v1](https://arxiv.org/abs/2609.07557v1) | [hktex](https://ccyyatnet.github.io/3D-research/hktex/) | 测地热核高斯，无需 UV 展开与接缝，96.6 KB 存储 |
| 2026-10-12 | Hunyuan3D Studio | [2509.12815v1](https://arxiv.org/abs/2509.12815v1) | [hunyuan3d-studio](https://ccyyatnet.github.io/3D-research/hunyuan3d-studio/) | 7 个模块串成 game-ready 产线，3.7M 部件标注网格 |
| 2026-10-30 | DHO / Flow3D-Pro | [2610.01233v1](https://arxiv.org/abs/2610.01233v1) | [flow3d-pro](https://ccyyatnet.github.io/3D-research/flow3d-pro/) | 流匹配 RL 不只推开负样本，还告诉它该去哪 |
| 2026-11-02 | GATOR | [2610.11215v1](https://arxiv.org/abs/2610.11215v1) | [gator](https://ccyyatnet.github.io/3D-research/gator/) | 先生成完整资产，再让 Agent 修纹理 |
| 2026-11-02 | Hi3D 3.0 / Twinkle3D | [2610.11685v1](https://arxiv.org/abs/2610.11685v1) | [hi3d3](https://ccyyatnet.github.io/3D-research/hi3d3/) | 物体专属保真度，铭文召回 82.1%，2048³ 水密网格 |
| 2026-11-02 | Channel Match | [2610.15321v1](https://arxiv.org/abs/2610.15321v1) | [channel-match](https://ccyyatnet.github.io/3D-research/channel-match/) | 少步 3D 生成的 latent 分布漂移：几何对了但材质错了 |
| 2026-11-03 | Video Diffusion Avatars | [2610.23772v1](https://arxiv.org/abs/2610.23772v1) | [video-diffusion-avatars](https://ccyyatnet.github.io/3D-research/video-diffusion-avatars/) | avatar 不必是一个 3D 资产；脸部 LPIPS ↓29% |
| 2026-11-03 | Gate3DGen | [2610.31649v1](https://arxiv.org/abs/2610.31649v1) | [gate3dgen](https://ccyyatnet.github.io/3D-research/gate3dgen/) | 「看起来更好」不等于「3D 更好」，单图净化 2.3 s |
| 2026-11-03 | SUPRA-Tex | [2610.22352v1](https://arxiv.org/abs/2610.22352v1) | [supra-tex](https://ccyyatnet.github.io/3D-research/supra-tex/) | 未观测区域不填零，MLLM 单步预测参考视图 PBR |
| 2026-11-03 | Texture Consolidation | [2610.36098v1](https://arxiv.org/abs/2610.36098v1) | [texture-consolidation](https://ccyyatnet.github.io/3D-research/texture-consolidation/) | 无神经网络，把互相矛盾的生成渲染缝成一张纹理图 |
| 2026-12-10 | Direct3D-V3 | [2611.26511v1](https://arxiv.org/abs/2611.26511v1) | [direct3d-v3](https://ccyyatnet.github.io/3D-research/direct3d-v3/) | 取消 VAE，在原生体素域直接去噪 SDF 网格，1536³ |
| 2026-12-11 | MIKU | [2611.07354v1](https://arxiv.org/abs/2611.07354v1) | [miku](https://ccyyatnet.github.io/3D-research/miku/) | 把 PBR 定义统一再谈材质生成：260K → 20K 自洽监督 |

> 合集页中 **16 篇**带 📖 专题标记（按 arXiv ID 精确匹配）。`TRELLIS 2`（2025-12 提交）与 `Hunyuan3D Studio`（2025-09 技术报告）不在 2026 年合集的收录范围内，因此没有对应绿卡，只在门户挂深度解读卡。

## 🛰️ 前沿追踪与主题调研（4 张常驻卡）

| 内容 | 类型 | 页面 | 规模 / 口径 |
|---|---|---|---|
| 2026 年 6 月以来 3D 生成论文速览 | 🛰️ 追踪合集 | [3d-generation-2026](https://ccyyatnet.github.io/3D-research/3d-generation-2026/) | 617 篇 / 5 方向 / 6 个月；arXiv 官方 API `cs.CV + cs.GR`，按 v1 提交日归月 |
| 3D 透明材质表示形式全景调研 | 📋 调研报告 | [transparent-materials](https://ccyyatnet.github.io/3D-research/transparent-materials/) | A–F 六类 14 种方案，对比矩阵 + 选型建议；含 [C2 细节子页](https://ccyyatnet.github.io/3D-research/transparent-materials/c2-details/) |
| PBR 材质生成专题梳理 | 📋 论文调研 | [pbr-materials](https://ccyyatnet.github.io/3D-research/pbr-materials/) | 25 篇论文 + glTF 通道覆盖检查（空白即机会点） |
| 原生 3D 纹理生成 · 9 篇论文研究资料 | 📚 外部资料页 | [native-3d-texture](https://ccyyatnet.github.io/3D-research/native-3d-texture/) | 19 张内嵌论文原图、训练契约与评测协议、左侧可跳转目录 |

附属页：[`ultratex/sample`](https://ccyyatnet.github.io/3D-research/ultratex/sample/)（UltraTex 样例）。

## 🧭 关注方向

- **3D 生成**：原生/结构化潜空间（TRELLIS、Hunyuan3D、Direct3D 系列）、自回归网格、Rectified Flow / Flow Matching、原生体素域扩散
- **3D 纹理与材质**：PBR 通道估计、多视图纹理生成、纹理缝合与 UV、透明材质表示、normal/position 几何条件驱动的 2D 编辑
- **重建与世界模型**：Feed-forward 3DGS 重建、场景生成、4D 与视频驱动的 avatar
- **编辑与理解**：Training-free 编辑、Agentic 后处理、3D VLM / MLLM、部件级推理
- **统一多模态**：AR + Diffusion 混合架构、跨任务能力迁移

<details>
<summary>🛠️ 维护约定与校验流程（维护者视角，点此展开）</summary>

| 项 | 约定 |
|---|---|
| 目录 | `docs/index.html` 为门户，子页为 `docs/<topic>/index.html`，站内链接一律相对路径 |
| 论文链接 | arXiv 链接显式带版本号（如 `.../abs/2611.26511v1`），避免内容漂移与弱网截断 |
| 合集补录 | arXiv 官方 API `(cat:cs.CV OR cat:cs.GR) AND submittedDate:[...]` 全量拉取 → 关键词粗筛 → 逐条读标题+摘要人工归类 → 按五方向写中文卡片；同步 hero 统计、月份 chip/面板、方向计数、Chart.js 数据、趋势观察与门户数字 |
| 绿卡联动 | 有专题页的卡片加 `has-deep` + `data-deep` + `📖 专题` 角标 + 深度解读链接，整卡 click/Enter/空格跳转；判定按 arXiv ID 精确匹配，主题综述页不标绿 |
| 校验栈 | 全站结构 / 相对链接 / 锚点 / 内联 JS 校验 + jsdom 交互断言（折叠、绿卡跳转、月份滑动台、拖拽后链接点击）+ HTMLParser 标签闭合 + Chrome headless 截图 |
| 部署 | commit 与 push 分开执行；push 后复核 `origin/main...HEAD = 0 0`，并轮询线上与本地逐字节一致（Pages 构建有延迟） |

</details>

## 📄 License

本项目基于 [Apache License 2.0](LICENSE) 开源。网页中论文内容、图表与原图版权归原作者所有，本仓库仅作学习与研究分享之用；外部引入的调研资料页保留其原有版式与署名。

---

> 持续更新中，欢迎 Star / Watch 跟踪最新进展。
