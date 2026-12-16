# 多体局域化与量子热化（ETH–MBL）：遍历性破缺、本态热化假说与无序相互作用量子体系

- **日期 / Date**：2026-12-16 21:07（Asia/Shanghai）
- **学科 / Field**：物理学（量子统计物理；量子热化；遍历性；无序相互作用多体系统；冷原子量子模拟）
- **状态 / Status**：Open — 形式化命题占位，未证明 / Open - formal statement, NOT proved
- **许可 / License**：Apache-2.0

> 本仓库是「本年度有望获得诺贝尔奖」候选课题的调研档案，不是获奖预测，也不是原创科研成果。详见文末「诚实边界」。

## 一、研究背景

经典统计物理把孤立多体系统趋于热平衡的过程建立在遍历性之上：系统在相空间充分遍历，局部自由度与其余自由度充分纠缠，慢观测量按经典流体力学方式弛豫，局部热力学平衡由此涌现。量子力学中，孤立系统的时间演化是线性的、谱是离散的，并不存在经典意义上的动力学混沌；那么量子多体系统为何会热化、在何种条件下不会热化，是量子统计物理长期的基础问题。

本态热化假说（Eigenstate Thermalization Hypothesis, ETH）给出了热化的量子版本：在可热化的遍历系统中，单个多体本征态就足以给出微正则统计平均，局部观测量在能量窗口内各本征态上的期望值彼此一致。与 ETH 相对，多体局域化（Many-Body Localization, MBL）描述一类受强无序约束的相互作用量子系统：即便存在相互作用，系统也不热化、长期保留对初态的记忆，表现为非遍历时间演化。MBL 因而成为已知少数在闭合系统中稳定规避热化的机制之一。

## 二、里程碑贡献（已核实，含归属划界）

1. **本态热化假说与孤立系统热化机制（1991/1994/2008）**：Deutsch（1991，Phys. Rev. A 43:2046）与 Srednicki（1994，Phys. Rev. E 50:888–901）先后提出本态热化假说；Rigol、Dunjko 与 Olshanii 在 *Nature* 发表 *Thermalization and its mechanism for generic isolated quantum systems*（Nature 452(7189):854–858，DOI 10.1038/nature06838），数值演示一般孤立量子多体系统弛豫到标准统计力学描述的热态，并指出热化发生在单个本征态层面，单条多体本征态即可计算热平均。
2. **相互作用体系中的多体局域化理论（2005/2006/2007）**：Gornyi、Mirlin 与 Polyakov（2005，Phys. Rev. Lett. 95:206603）与 Basko、Aleiner 与 Altshuler（2006，Annals of Physics 321:1126–1205，DOI 10.1016/j.aop.2005.11.014）独立论证：在单粒子态已局域化的无序体系中，加入适度相互作用后，局域化在高能多体态下依然稳定，系统在低于临界温度时电导为零、无法仅凭电子—电子相互作用建立热平衡；Oganesyan 与 Huse（2007，Phys. Rev. B 75:155116）以高温相互作用费米子的局域化刻画了这一转变。
3. **涌现准局域守恒量（l-bit / LIOM）唯象理论（2013/2014）**：Serbyn、Papić 与 Abanin（2013，Phys. Rev. Lett. 111:120601）以及 Huse、Nandkishore、Serbyn 与 Papić（2014，Phys. Rev. B 90:174202）提出 MBL 相由一整套广延的准局域守恒量（LIOM，或称 l-bit）刻画，相互作用被约束在这些自由度之间，从而解释系统为何不热化、纠缠熵为何呈对数增长，并预言局域可观测量长期弛豫到由初态决定的非热值。
4. **冷原子实验观测一维 MBL（2015，Science）**：Schreiber、Hodgman、Bordia、Lüschen、Fischer、Vosk、Altman、Schneider 与 Bloch 在 *Science* 发表 *Observation of many-body localization of interacting fermions in a quasirandom optical lattice*（Science 349(6250):842–845，DOI 10.1126/science.aaa7432；arXiv:1501.05661）。实验在慕尼黑大学与马克斯·普朗克量子光学研究所（Garching）完成，在一维准无序光晶格中制备电荷密度波初态，以奇偶格点占据失衡度为序参量：弱无序下系统遍历热化、初态序被擦除，超过临界无序强度后初态序显著留存，由此标定遍历相与非遍历 MBL 相的边界。
5. **系统综述与理论整合（2015/2019）**：Nandkishore 与 Huse（2015，Annu. Rev. Condens. Matter Phys. 6:15–38，DOI 10.1146/annurev-conmatphys-031214-014726）综述孤立量子系统的热化、ETH 与 MBL 唯象；Abanin、Altman、Bloch 与 Serbyn（2019，Rev. Mod. Phys. 91:021001）在 Colloquium 中整合 MBL、热化与纠缠结构，梳理 LIOM、对数纠缠增长、局域化保护有序以及 MBL—遍历转变。

**关键人物背景（已核实）**：
- **Boris L. Altshuler**、**Igor L. Aleiner** 与 **David A. Huse**：因多体局域化、相关相变及其对热化与遍历性的含义，获 2022 年美国物理学会 Lars Onsager 奖；Aleiner 为哥伦比亚大学教授（后亦参与 Google Quantum AI），Huse 为普林斯顿大学理论凝聚态物理教授。
- **Ehud Altman**：以色列魏茨曼科学研究所凝聚态物理系教授（后任职 UC Berkeley），MBL 理论与冷原子实验合作的核心理论家之一。
- **Immanuel Bloch**：慕尼黑大学与马克斯·普朗克量子光学研究所教授，冷原子量子模拟与光晶格实验代表人物，2015 年 MBL 实验的通讯作者之一。
- **Marcos Rigol**：宾夕法尼亚州立大学教授，ETH 与孤立系统热化数值研究的代表人物之一。

**归属与避让划界**：本仓记录 MBL 与量子热化这一研究方向，不主张任何学者已获诺贝尔物理学奖。经核对诺贝尔官网物理学奖全名单，上述学者迄今不在列；该方向未获诺贝尔物理学奖。需避让的相邻已获奖方向（近年物理学奖得主）：2026 年 Francis Halzen（IceCube 天文台与天体物理起源高能中微子）、2025 年 John Clarke、Michel H. Devoret 与 John M. Martinis（电路中宏观量子隧穿与能量量子化）、2024 年 John J. Hopfield 与 Geoffrey Hinton（人工神经网络驱动的机器学习基础发现与发明）、2023 年 Pierre Agostini、Ferenc Krausz 与 Anne L’Huillier（阿秒光脉冲研究物质电子动力学）、2022 年 Alain Aspect、John Clauser 与 Anton Zeilinger（纠缠光子实验与贝尔不等式检验）。本仓与已登记物理课题区分：其他条目分别聚焦拓扑物态、量子计算与量子模拟、引力与宇宙学、精密测量、凝聚态输运等；本课题聚焦量子热化与遍历性破缺这一统计物理基础问题，核心是 ETH 与 MBL 对照及其实验观测。需说明：已登记的「光晶格中玻色/费米哈伯德模型量子模拟与量子气体显微镜」条目以强关联量子模拟为主题，与本课题以热化—遍历性为主线不同，二者仅在冷原子实验平台上相邻。

## 三、待解命题（开放，NOT proved）

本仓库的 `Topic.lean` 仅放置占位命题 `candidateStatement : Prop := True`，并以 `sorry` 标记为开放目标。MBL/ETH 涉及可形式化的谱、本征态与纠缠结构问题，但本仓未在 Lean/Mathlib 中建立相应模型与证明。开放问题包括：在何种无序强度、相互作用与维度下，多体态稳定保持局域化而不热化；ETH 在哪些模型中被严格满足、在哪些系统中破缺；MBL 相的 LIOM 描述与纠缠熵对数增长能否在更大系统与更高维度得到严格刻画；以及实验上如何区分极慢弛豫与真正的非遍历不动态。

需要说明：本仓库的 `Topic.lean` 仅为与本系列仓库统一结构而保留的占位 stub；其中 `sorry` 标记的是「未作证明/无证明对象」，并非一个尚未完成的数学证明。模型参数、维度、无序类型与数值结果以原始论文与综述为准，本仓库不杜撰未核实的系统尺寸、转变阈值或观测精度。

## 四、预期贡献

- 梳理 ETH 与 MBL 路线的提出脉络、核心概念（遍历性、本态热化、LIOM、纠缠增长、非遍历相）与里程碑文献，作为物理学候选评估的可追溯事实底本。
- 记录其应用方向：闭合量子系统的热化边界、量子信息保护与局域化保护有序、驱动系统与时间晶体等非平衡物态的热力学稳定性、冷原子/离子阱/超导比特等合成量子体系的热化研究平台。
- 为后续比较其他统计物理、凝聚态与量子信息候选、比对其理论论证与实验证据提供结构化参照。

## 五、局限与风险

- 物理学奖评选具有主观性与不确定性，地域平衡、历史时机、委员会偏好与议题热度等因素都可能左右结果，本仓库不预判归属。
- MBL 在二维与更高维度、有限温度与开放系统中的稳定性仍是活跃争议问题；部分早期小系统数值证据在更大尺寸下受到质疑，相关结论依赖模型、无序类型与可观测量的选取。
- 热化与遍历性判据依赖系统是否真正孤立、残余环境耦合与测量口径，不同实验平台的可观测签名不完全等价。
- 关于其方法、贡献与适用范围的概括，是对公开论文与综述资料的整理，不构成原创统计物理结论。
- 本课题不构成对诺贝尔物理学奖结果的预测，也不代表原创科研主张。
- 「有望获诺奖」仅为基于公开影响力、历史地位与学科声誉的选题判断；上述学者迄今未获诺贝尔物理学奖，本档案不构成获奖预测。

## 六、关键资料 References

1. Schreiber, M., Hodgman, S. S., Bordia, P., Lüschen, H. P., Fischer, M. H., Vosk, R., Altman, E., Schneider, U., & Bloch, I. (2015). *Observation of many-body localization of interacting fermions in a quasirandom optical lattice*. Science 349(6250):842–845. DOI: 10.1126/science.aaa7432：https://www.science.org/doi/10.1126/science.aaa7432 （arXiv 镜像：https://arxiv.org/html/1501.05661v1 ）
2. Rigol, M., Dunjko, V., & Olshanii, M. (2008). *Thermalization and its mechanism for generic isolated quantum systems*. Nature 452(7189):854–858. DOI: 10.1038/nature06838：https://www.nature.com/articles/nature06838
3. Basko, D. M., Aleiner, I. L., & Altshuler, B. L. (2006). *Metal–insulator transition in a weakly interacting many-electron system with localized single-particle states*. Annals of Physics 321:1126–1205. DOI: 10.1016/j.aop.2005.11.014（arXiv 镜像：https://arxiv.org/pdf/cond-mat/0506617.pdf ）
4. Nandkishore, R., & Huse, D. A. (2015). *Many-body localization and thermalization in quantum statistical mechanics*. Annual Review of Condensed Matter Physics 6:15–38. DOI: 10.1146/annurev-conmatphys-031214-014726：https://inspirehep.net/literature/1288518
5. Abanin, D. A., Altman, E., Bloch, I., & Serbyn, M. (2019). *Colloquium: Many-body localization, thermalization, and entanglement*. Reviews of Modern Physics 91:021001：https://research-explorer.ista.ac.at/download/6477/6478/RevModPhys.91.021001.pdf （arXiv：https://arxiv.org/pdf/1804.11065 ）
6. NobelPrize.org — 全部诺贝尔物理学奖名单（近年得主避让核对；上述 MBL/ETH 学者不在列）：https://www.nobelprize.org/prizes/lists/all-nobel-prizes-in-physics/all/

## 七、仓库结构

```
doubao-nobel-many-body-localization-eth-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要，与中文章节逐条对齐
├── Topic.lean         # Lean 4 开放命题占位（namespace NobelDaily；sorry 未证）
├── lakefile.toml      # Lake 配置，defaultTargets 与 lean_lib 名为 NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md       # 0.1.0 初始条目（中英双语）
```

## 八、诚实边界

- 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。该方向核心学者迄今未获诺贝尔物理学奖，提名保密，无公开可核实正式提名。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中 `sorry` 不代表已完成证明，`candidateStatement : Prop := True` 仅为占位，本仓未在 Lean 中实现谱、本征态与纠缠模型。
- 本档案依据公开论文、综述与机构资料客观记录，不代表对任何个人、机构或奖项的立场。

## 许可

Apache-2.0 License。
