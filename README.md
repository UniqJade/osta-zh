# OSTA · 简体中文版

**语言 / Languages**　简体中文 · [English](README.en.md)

用 R 和 Bioconductor 学习空间转录组分析。从读入空间坐标、表达矩阵和组织图像开始，逐步进入质量控制、空间分析和跨平台整合。本书适合有一点 R 基础、刚开始分析空间数据的读者。 [英文原书](https://bioconductor.org/books/3.24/OSTA/)

## 开始阅读

[**在线阅读**](https://uniqjade.github.io/osta-zh/) · [术语表](https://uniqjade.github.io/osta-zh/glossary.html) · [关于译本](https://uniqjade.github.io/osta-zh/about.html)

从首页侧栏浏览全书。第一次接触空间数据，可以先读「空间组学」和「基础架构」，再用两个平台各自的质量控制章节学习如何读图。 [空间组学](https://uniqjade.github.io/osta-zh/pages/bkg-spatial-omics.html) · [基础架构](https://uniqjade.github.io/osta-zh/pages/bkg-infrastructure.html) · [测序质控](https://uniqjade.github.io/osta-zh/pages/seq-quality-control.html) · [成像质控](https://uniqjade.github.io/osta-zh/pages/img-quality-control.html)

## 主要内容

| 部分 | 内容 |
| --- | --- |
| [背景 · Background](https://uniqjade.github.io/osta-zh/pages/bkg-introduction.html) | 空间组学、数据类、数据导入和 Python 互操作 |
| [测序型平台 · Sequencing-based platforms](https://uniqjade.github.io/osta-zh/pages/seq-introduction.html) | 读段处理、质控、解卷积和 Visium 分析流程 |
| [成像型平台 · Imaging-based platforms](https://uniqjade.github.io/osta-zh/pages/img-introduction.html) | 细胞分割、质控、邻域和亚细胞分析，以及 Xenium 与 CosMx 流程 |
| [通用分析 · Platform-independent analyses](https://uniqjade.github.io/osta-zh/pages/ind-normalization.html) | 归一化、降维、聚类、特征选择、空间统计和图像分析 |
| [多样本分析 · Multiple-sample analyses](https://uniqjade.github.io/osta-zh/pages/mult-diff-spatial-patterns.html) | 比较空间模式和共定位，分析组织结构 |
| [跨平台分析 · Cross-platform analyses](https://uniqjade.github.io/osta-zh/pages/crs-spatial-registration.html) | 配准、插补及 Xenium 与 Visium 联合分析 |
| [附录 · Appendices](https://uniqjade.github.io/osta-zh/pages/apx-acknowledgments.html) | 致谢、相关资源、会话信息和引文 |

## 阅读说明

- 试读版包含欢迎页、38 章和 4 篇附录，基于 Bioconductor 3.24 的 OSTA 1.3.0。标题、段落和图注按英文在上、中文在下排列，读者可以沿用原书的 Quarto 侧栏和章内目录。
- R 和 Python 示例、保存输出和公式沿用原书。部分厂商示意图提供英文版原图链接，双语图注留在原处。第 10 章质控示例已有 R 实跑记录。 [关于译本与图源](https://uniqjade.github.io/osta-zh/about.html)
- 单细胞数据分析和 R 基础可参阅姊妹译本。 [OSCA 简体中文版](https://uniqjade.github.io/osca-zh/)

## 反馈与致谢

欢迎报告译文、排版和链接问题。请附上章节网址、对应段落和修改建议。 [提交反馈与勘误](https://github.com/UniqJade/osta-zh/issues)

感谢原作者 Helena L. Crowell、Mark D. Robinson、Stephanie C. Hicks、Lukas M. Weber，以及维护者和贡献者。本译本加入了简体中文翻译、双语排版和译注。 [许可与署名](LICENSE.md) · [原书引文](https://bioconductor.org/books/3.24/OSTA/pages/apx-citation.html)
