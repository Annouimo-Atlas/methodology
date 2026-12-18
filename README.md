# 人与 AI 的协作方法

本仓库集中维护个人实践中形成的跨项目协作方法。README 面向人，说明如何组织协作；AGENTS.md 面向 AI，说明在实际任务中应如何工作。两者不重复维护同一套要求。

## 如何组织协作

软件开发的主要成果是满足实际需求的产品。人主要负责产品体验、核心行为和重要设计决策，可以让 AI 独立完成一轮建设，再通过实际运行效果、语义文件树和 Git 变化审核成果，而不必持续监督实现。

学习与研究还需要人真正形成认识。可以围绕实际问题与 AI 讨论，让 AI 自主积累材料。希望深入理解一个专题时，独立复述、解题或推导是有价值的检验方式；日常复习不必为每次问答安排这些环节。

日常局部研究笔记可交给 AI 自主积累；准备结束一轮研究或交接时，可以主动要求 AI 编写阶段研究总结。需要回顾每天的经历与认识时，可另行要求 AI 编写纪要，由 AI 将可公开的纪要直接归档至 [chronicle](https://github.com/Annouimo-Atlas/chronicle)，无需默认复制到个人日记。两者不必同时编写。

## 仓库与分支

仓库是长期管理单位，不必与每次研究任务一一对应。独立建仓可以降低单个仓库的认知成本，但也会增加管理、协作配置和跨仓库阅读的成本。

个人学习与自由研究默认在 [research](https://github.com/Annouimo-Atlas/research) 中开展。不同研究活动按实际内容组织目录，需要独立建设现场时，可以开设研究分支。借助各分支的语义文件树关注列，在较大的仓库中也能聚焦当前任务。

只有当独立管理有明确收益时，才考虑单独建立仓库。例如独立运行与交付的工程、需要隔离协作者或数据权限的研究，以及具有独立管理需求的科研项目。研究的深入程度、持续时间、文件数量或是否包含代码，本身都不构成独立建仓的理由。已有项目中的研究留在原项目中，不重复保存到 research。

人决定仓库归属、分支安排及重要成果的合并。具体的目录组织与建设方式在实际协作中逐步完善，不预先建立完整分类体系。

## 如何使用协作约定

在项目的 AGENTS.md 中引用适用的协作约定，让 AI 主动读取；项目自身只保留特有的要求，不抄录通用内容。

- [通用 AI 协作方法](AGENTS.md)
- [软件开发中的 AI 协作](软件开发/AGENTS.md)
- [学习与研究中的 AI 协作](学习与研究/AGENTS.md)

具体维护语义文件树或阶段标注时，参考[语义标注](语义标注.md)；编写纪要时，参考[纪要仓库协作约定](https://github.com/Annouimo-Atlas/chronicle/blob/main/AGENTS.md)。这些说明按需读取，不属于每次协作的必读内容。

## 实践参考

以下引用真实建设成果，按实际需要阅读，不作为统一目录模板或另一套规范。

- [methodology](https://github.com/Annouimo-Atlas/methodology)：简单的仓库组织、[语义文件树](semantic.toml)与[阶段标注](commits.toml)。
- [Arbor](https://github.com/Annouimo/Arbor)：原生应用的工程职责划分、[工程语义文件树](https://github.com/Annouimo/Arbor/blob/main/semantic.toml)及[阶段建设记录](https://github.com/Annouimo/Arbor/blob/main/records/2026-12-14-arbor-0.3.md)。
- [Folio](https://github.com/Annouimo/Folio/blob/main/AGENTS.md)：引用通用方法后，项目约定集中保留编辑器特有要求。
- [electric-propulsion-lab](https://github.com/Annouimo/electric-propulsion-lab/tree/main/projects)：按研究专题组织正式成果与局部探索材料，阶段总结见[根目录 records](https://github.com/Annouimo/electric-propulsion-lab/tree/main/records)。
- [research](https://github.com/Annouimo-Atlas/research)：尚处于最小初始化阶段的个人研究空间，不预设学科分类。

方法形成的过程与实践依据见 [阶段研究总结](records/2026-12-15-协作方法研究阶段总结.md)。当前约定随实际使用修正，历史记录保留当时的认识。
