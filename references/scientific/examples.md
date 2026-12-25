# 科研图例与提示词索引

按读者要比较的关系挑一张即可。图例用于观察构图，不作为新论文的证据。图片均为本地副本，不依赖其他技能。若交付的提示词需独立使用，将看到的特征写入文字，别要求模型访问本地路径。

## 方法与机制

前三张 JPG 和时空观测图来自原技能 ccf-visual-composer 的 references，其余来自原项目 skills/assets/visual-showcase。保留原文件名便于追溯。论文图片仅作参考，原图署名与权利归原作者。

| 参考图 | 可借鉴的处理 |
|---|---|
| [多模态证据](../../assets/scientific/architecture/66520a88cbdb4da9f45191ef3ef8f613.jpg) | 三阶段浅色分组，底部横条横跨各阶段，区分公共信息与主路径 |
| [学习与执行](../../assets/scientific/architecture/bf744d51b865c5e705b25fc558407cf9.jpg) | 两个阶段并列，共用信息放在中间，跨区箭头标明方向 |
| [图遍历与匹配](../../assets/scientific/architecture/f32d9325102aaf8ffab93d4b613c3318.jpg) | 局部子图与公式靠近对应操作，汇总过程独立成行 |
| [时空观测](../../assets/scientific/mechanism/image.png) | 全景、关键帧、局部歧义按阅读顺序排列 |
| [LLaVA-4D 图 2](../../assets/scientific/architecture/llava-4d-figure-2-iclr-2026.png) | 由下至上的多路表示、色块序列与投影位置 |
| [DynTrace 分阶段架构](../../assets/scientific/architecture/dyntrace-method-architecture-gpt-image-2.png) | 演示用分区标题，中段留给关键转换 |
| [DynTrace 论文机制](../../assets/scientific/mechanism/dyntrace-paper-mechanism-llava4d-reference.png) | 细线开放分组，下方输入与上方汇合输出 |
| [DynTrace 横向展示](../../assets/scientific/mechanism/dyntrace-ppt-poster-reference-driven.png) | 以同一组帧贯穿平行分支，右侧收束 |

## 定量图的布局参考

以下示例只借用图层关系与版式。不要复用数值、实验结论或图内标签。

| 观察目的 | 示例 |
|---|---|
| 密度、边缘分布与分位数 | [密度与响应](../../assets/scientific/visualization/analysis-density-quantiles.png)、[联合分布](../../assets/scientific/visualization/analysis-joint-distribution.png)、[山脊图](../../assets/scientific/visualization/showcase-04-run-stability-ridgeline.svg) |
| 配对变化与过程 | [配对效应](../../assets/scientific/visualization/analysis-paired-effects.png)、[过程与类别](../../assets/scientific/visualization/analysis-dynamics-categories.png)、[斜率图](../../assets/scientific/visualization/showcase-02-revision-lift-slopegraph.svg) |
| 排名与基准比较 | [棒棒糖图](../../assets/scientific/visualization/showcase-01-claim-strength-lollipop.svg)、[分组柱图](../../assets/scientific/visualization/showcase-10-grouped-benchmark-bars.svg)、[小倍数图](../../assets/scientific/visualization/showcase-05-analysis-small-multiples.svg) |
| 参数、矩阵与相关性 | [响应面与切片](../../assets/scientific/visualization/analysis-response-slices.png)、[覆盖矩阵](../../assets/scientific/visualization/showcase-03-evidence-coverage-heatmap.svg)、[相关矩阵](../../assets/scientific/visualization/showcase-12-correlation-analysis-heatmap.svg) |
| 多变量筛选 | [生物数据图组](../../assets/scientific/visualization/analysis-biological-atlas.png)、[火山图](../../assets/scientific/visualization/showcase-11-volcano-candidate-screen.svg)、[气泡图](../../assets/scientific/visualization/showcase-07-opportunity-bubble-map.svg) |
| 概览与汇报 | [数表](../../assets/scientific/visualization/showcase-08-evidence-dashboard-table.svg)、[组成占比](../../assets/scientific/visualization/showcase-09-evidence-composition-donut.svg)、[径向概览](../../assets/scientific/visualization/showcase-06-readiness-radial-scorecard.svg)、[综合面板](../../assets/scientific/visualization/showcase-13-composite-analysis-dashboard.svg) |

## 检索原创提示词

在技能根目录运行。样例为演示情境，套用时按用户材料重写所有科学内容，需图样例只有在相应素材可用时才可直接使用。

```bash
python3 scripts/search_prompts.py search "架构图 融合" --category scientific-figure
python3 scripts/search_prompts.py view sci-fusion
```

主线与条件可查 `sci-fusion`、`sci-training`、`sci-loop`。机制与多参考图可查 `sci-observation`、`sci-references`。排版与修改可查 `sci-ablation`、`sci-hybrid`、`sci-edit`。
