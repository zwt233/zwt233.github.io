---
layout: archive
title: "About-CN"
permalink: /about-cn/
author_profile: true
---
**中文Bio:**

张文涛，北京大学国际机器学习研究中心助理教授、研究员、博士生导师，**国家级青年人才、北大—腾讯大模型数据联合实验室主任，北京中关村学院兼职博导&amp;项目负责人，上海 AI Lab兼职博导。**博士毕业于北京大学并师从崔斌教授，曾任职于**腾讯机器学习平台部、Apple AIML 和加拿大 Mila 人工智能实验室**。主要研究方向为**以数据为中心的人工智能（Data-Centric AI）、大模型数据基础设施（LLM Data Infra）、数据智能体（Data Agent）与 AI4Science**，聚焦大模型时代的数据基础设施，探索**可复用、可扩展、可验证**的下一代 AI 基础设施。

近五年以**第一作者或通讯作者发表 CCF-A 类论文 100 余篇**，谷歌学术引用 **20,000+ 次**，多次入选 **Elsevier 世界前 2% 顶尖科学家**，位列 **CSRankings 2026 北京大学 AI/ML 及 AI+Data 方向学者首位**。担任 **NeurIPS、ICLR、AAAI、ACL、WWW 和 SIGKDD** 等国际顶级会议领域主席，主持国家自然科学基金、科技部、教育部、北京市科委及校企合作科研项目 **20 余项**。

曾获**广东省科技进步特等奖、中国电子学会科技进步一等奖、世界互联网大会领先科技成果奖**，三次获得最佳论文奖：**WWW 2022、APWeb 2023、CIKM 2024**。入选**智源学者、浦江青年学者、北京大学博雅青年学者、未名青年学者、ACM SIGMOD China 新星奖、世界人工智能大会云帆奖**等。课题组构建 **DataFlow、DataFlex、MinerU 和 Angel** 等开源系统，形成面向 **Data-Centric AI** 的系统化工具链和基础设施。本人及团队主导或参与的开源项目累计获 **GitHub Stars 超 10 万**。

**邮箱**: wentao.zhang@pku.edu.cn

**[Wechat (微信)](https://zwt233.github.io/wechat/)**: z1299799152

**办公地点**: 北京大学静园6号院217室

**招生与实习**

依托[北京大学国际机器学习研究中心](https://cmlr.pku.edu.cn/)招收博士生，通过[上海 AI Lab](https://www.shlab.org.cn/)、[北京中关村学院](https://www.bza.edu.cn/)等平台招收联培博士生。依托北京大学[数学科学学院大数据专业硕士项目](https://math.pku.edu.cn/yjs/yjszs/ssyjs/zstz/)和[软件与微电子学院](https://ss.pku.edu.cn/zsxx/zstz/index.htm)招收硕士生。

长期招收实习生，可远程或校外实习。建议申请 2027 年秋季入学的博士生和硕士生先联系实习。如有意向，请直接联系我。


<!-- I am looking for the following positions:
- Faculty (Assistant Professor) in Academic
- Research Scientist in Industry -->

<!-- **<font color=red>I’m on job market now!</font>**
**<font color=red>If you are interested in me, contact me via Email or Wechat.</font>** -->

Research Interests
---
+ **Data-centric ML**: annotation, augmentation, imbalance, noise, distillation, out-of-distribution, heterogeneity, and privacy.

+ **Graph ML**: graph neural network, graph representation learning.

+ **ML Systems**: large-scale distributed training, AutoML, and data-centric ML platform.

+ **Interdisciplinary Application**: AI4Science (e.g., drug and protein), and AI4Industry (e.g.,recommender system and anomaly detection).

A summary of my recent works:
- **Data-centric ML on graph**: how to prepare high quality and quantity data for graph ML? <br>
   - Data annotation 
	    - Better efficiency [[ALG, ***SIGMOD 21***](https://dl.acm.org/doi/10.1145/3448016.3457325)]
		- Model free [[Grain, ***VLDB 21***](http://vldb.org/pvldb/vol14/p2473-zhang.pdf)]
	    - Noise handling[[RIM, ***NeurIPS 21***](https://openreview.net/forum?id=CEkbBN_-Ja8), <font color=orange>Spotlight</font>]
	    - Simplifying the labeling task [[IGP, ***ICLR 22***](https://openreview.net/pdf?id=USC0-nvGPK)]
   
	- Feature engineering (Complex model --> better features + simple model)
	    - Feature/label smoothing + simple model [[NDLS, ***NeurIPS 21***](https://arxiv.org/pdf/2110.14377), <font color=orange>Spotlight</font>]
	    - Unsupervised and non-parametric feature smoothing [[NAFS, ***ICML 22***](https://arxiv.org/abs/2206.08583)]
	    - Graph-based MLP deployed at Tencent [[GAMLP, ***KDD 22***](https://arxiv.org/pdf/2108.10097)]
	    - Inference at large scale [[NAI, ***ICDE 24***](https://arxiv.org/abs/2211.00495)]
	    - Experimental evaluation [[AIR, ***KDD 22***](https://arxiv.org/pdf/2108.00955)]
	- Data distillation 
	    - Offline distillation [[RDD, ***SIGMOD 20***](https://dl.acm.org/doi/10.1145/3318464.3389706)]
	    - Online distillation [[ROD, ***KDD 21***](https://arxiv.org/pdf/2107.11789)]
    

- **ML Systems**:  how to make machine learning faster and easier? <br>
   -  Distributed ML & AutoML
	    - Distributed NAS on graph [[PasCa, ***WWW 22***](https://arxiv.org/abs/2203.00638),  <font color=orange>Best Student Paper Award</font>]
	    - Deep and flexible NAS on graph [[DF-GNAS, ***ICML 22***](https://arxiv.org/abs/2206.08582)]
	    - Scalable graph learning [[SGL](https://github.com/PKU-DAIR/SGL)]![GitHub Repo stars](https://img.shields.io/github/stars/PKU-DAIR/SGL?style=social)
	    - Distributed graph learning [[Angel Graph](https://github.com/Angel-ML/angel/blob/master/docs/overview/angel_graph_sona.md)]![GitHub Repo stars](https://img.shields.io/github/stars/Angel-ML/Angel?style=social)
	    - End-to-End AutoML [[MindWare, ***VLDB 21***](https://arxiv.org/pdf/2107.08861)]![GitHub Repo stars](https://img.shields.io/github/stars/PKU-DAIR/mindware?style=social)
	    - Black box optimization [[OpenBox, ***KDD 21***](https://arxiv.org/pdf/2106.00421)]![GitHub Repo stars](https://img.shields.io/github/stars/PKU-DAIR/open-box?style=social)
	    - Large-scale hyper-parameter tuning [[Hyper-Tune, ***VLDB 22***](https://arxiv.org/pdf/2201.06834)]
	    - Distributed GNN training[[The First Survey of Distributed GNN Training, ***Arxiv 22***](https://arxiv.org/abs/2211.00216)]


- **Interdisciplinary Application**:  how to use machine learning in real applications?
   - AI4Industry 
	    - GNN-based recommendation [[The First Survey of GNN-based RS, ***CSUR 22***](https://arxiv.org/pdf/2011.02260)]
	    - GNN-based recommendation system deployed at Taobao [[Zoomer, ***ICDE 22***](https://arxiv.org/abs/2203.12596)]
	- AI4Science
	    - Diffusion models [[The First Survey of Diffusion Models, ***CSUR 23***](https://arxiv.org/abs/2209.00796)]
	    - AutoML for biology [[AutoDC, ***Bioinformatics 22***](https://academic.oup.com/bioinformatics/article/38/13/3415/6588096)]


{% comment %}
**<font color=red>What's New</font>**
------
* **2026-07**: 4 papers are accepted by ***ACM MM 2026***.
* **2026-07**: One paper is accepted by ***COLM 2026***: ***Variational Co-Evolution via Reinforcement Learning***.
* **2026-07**: One paper is accepted by ***IEEE TPAMI***: ***Aligning Condensed Graph via Hashing: A New Insight for Federated Graph Learning***.
* **2026-06**: I am awarded ***[Special Prize of Guangdong Science and Technology Progress Award](https://www.sme-gov.cn/guangdong-news-173213.html)（广东省科技进步特等奖）***.
* **2026-04**: One survey paper is accepted by the ***IJCAI-ECAI 2026 Survey Track***: ***[Towards Automated Kernel Generation in the Era of LLMs](https://arxiv.org/abs/2601.15727)***.
* **2023-10**: One paper is accepted by ***ICDE 2024***.
* **2023-10**: 🏆 We win the ***<font color=orange>Best Paper Runner Up Award </font>***  in ***APWeb-WAIM 2023***.
* **2023-09**: One paper is accepted by ***ACM Computing Survey 2023***.
* **2023-09**: One paper is accepted by ***NeurIPS 2023***.
* **2023-08**: One paper is accepted by ***VLDB 2024***.
* **2023-08**: One paper is accepted by ***APWEB-WAIM 2023***.
* **2023-08**: One paper is accepted by ***CIKM 2023***.
* **2023-08**: Our book about [Diffusion Model](https://item.jd.com/10081252433153.html) is now avaliable. 
* **2023-05**: One paper is accepted by ***TKDE 2023***.
* **2023-05**: One paper is accepted by ***SIGKDD 2023***.
* **2023-05**: One paper is accepted by ***VLDB 2023***.
* **2023-03**: One paper is accepted by ***SIGMOD 2023***.
* **2022-11**: One paper is accepted by ***AAAI 2023***.
* **2022-11**: One paper is accepted by ***ICDE 2023***.
* **2022-10**: One paper is accepted by ***VLDBJ 2022***.
* **2022-09**: One paper is accepted by ***NeurIPS 2022***.
* **2022-09**: I am awared [Rising Star](https://mp.weixin.qq.com/s/Lecza9L8zgZYDPdKpkP2XA) (云帆奖-明日之星) in World AI Conference, 2022. 
* **2022-06**: I am honor to present the [valedictorian](https://mp.weixin.qq.com/s/05TJIrxMcBeDnXoCvYnXbg) for the class of 2022 in CS of PKU.
* **2022-06**: I receive my Ph.D. degree in computer science from Peking University with [Outstanding Doctoral Dissertation Award](https://grs.pku.edu.cn/xwgz11/xxgk11/xwsy111/364670.htm).
* **2022-05**: One paper is accepted by the journal ***VLDBJ 2022***.
* **2022-05**: Four papers are accepted by the conference ***SIGKDD 2022***.
* **2022-05**: Two papers as first author, have been accepted by ***ICML 2022***.
* **2022-05**: One paper related to AutoML, has been accepted by ***Bioinformatics 2022***.
* **2022-04**: 🏆 We win the ***<font color=orange>Best Student Paper Award </font>***  in ***WWW 2022*** !
* **2022-04**: We release our first version of the scalable graph learning toolkit--[SGL](https://github.com/PKU-DAIR/SGL).
* **2022-03**: One paper is selected as the Best Paper Award Nominees in ***WWW 2022***. The corresponding PasCa system (integrated into SGL) will be open source next month!
* **2022-03**: One paper as corresponding author, related to GNN-based Recommendation, has been accepted by the journal ***ACM Computing Survey 2022*** .
* **2022-01**: One paper related to graph-based recommendation, has been accepted by the conference ***ICDE 2022*** .
* **2022-01**: One paper as first author, related to graph data annotation, has been accepted by the conference ***ICLR 2022*** .
* **2022-01**: One paper related to our large scale Hyper-paramater Tuning system, has been accepted by the conference ***VLDB 2022*** .
* **2022-01**: I accepted the invitation to serve as Program Committee member of the Research Track of ACM ***SIGKDD 2022***.
* **2022-01**: One paper as first author, related to our scalable graph NAS system, has been accepted by the conference ***WWW 2022*** .
* **2021-12**: Our OpenBox team won the “Outstanding Winner” at the openGCC contest in [CCF ChinaSoft 2021](https://mp.weixin.qq.com/s/8JX5ymkUt5MvDcHLOjB3Xw). Congratulations!
* **2021-09**: Two papers as first author, related to scalable graph learning and graph data annotation, have been accepted by the conference ***NeurIPS 2021*** with ***<font color=orange>Spotlight (< 3%)</font>***. 
* **2021-08**: We propose [GAMLP](https://github.com/PKU-DAIR/GAMLP/blob/main/GAMLP.pdf), a scalable and efficient graph model, which achieves the **top #1** performance in three public and largest ogbn graphs (i.e., ogbn-papers100M, ogbn-products, and ogbn-mag)! See the **leaderboards** [here](https://ogb.stanford.edu/docs/leader_nodeprop/).
* **2021-07**: One paper as first author, related to large-scale graph data selection, has been accepted by the conference ***VLDB 2021***.
* **2021-07**: One paper as co-first author, related to deep GNN, has been accepted by the journal ***TKDE 2021***.
* **2021-06**: One paper as third author, related to our AutoML system -- [VocalnoML](https://github.com/PKU-DAIR/soln-ml), has been accepted by the conference ***VLDB 2021***.
* **2021-05**: Three papers, related to sparse graph, graph decomposition and our blackbox optimization (BBO) system -- [OpenBox](https://open-box.readthedocs.io/en/latest/), are accepted by the conference ***SIGKDD 2021***.
* **2021-03**: As the only person in China, I was selected as an [Apple Scholar in AI/ML](https://machinelearning.apple.com/updates/apple-scholars-aiml-2021). Many thanks to Apple!
* **2021-03**: One paper as first author has been accepted by the conference ***SIGMOD 2021***. Looking forward to the meeting in Xi'an this summer!  

{% endcomment %}

Contributed Open-source Projects
------
* [Angel](https://github.com/Angel-ML/angel): a high-performance distributed machine learning and graph computing platform, jointly designed by Tencent and PKU. ![GitHub stars](https://img.shields.io/github/stars/Angel-ML/Angel.svg)
<p align="center">
<img src="/images/angel_logo.png" width="30%"> 
</p>
  
* [SGL](https://github.com/PKU-DAIR/SGL): a scalable graph learning toolkit for extremely large graph datasets. ![GitHub stars](https://img.shields.io/github/stars/PKU-DAIR/SGL.svg)

* [MindWare](https://github.com/PKU-DAIR/mindware): a powerful AutoML system, which automates feature engineering, algorithm selection and hyperparameter tuning. ![GitHub stars](https://img.shields.io/github/stars/PKU-DAIR/mindware.svg)
<p align="center">
<img src="/images/mindware.png" width="30%">
</p>

* [OpenBox](https://github.com/PKU-DAIR/open-box): an efficient open-source system designed for solving generalized black-box optimization (BBO) problems. ![GitHub stars](https://img.shields.io/github/stars/PKU-DAIR/open-box.svg)
<p align="center">
<img src="/images/Openbox.png" width="30%">
</p>
  
项目荣誉
------

- **2026 · DataFlow** — [InfoQ 极客传媒「2026 中国技术力量年度榜单」](https://mp.weixin.qq.com/s/tZdSEKxpf7XY2wTxhUvUQA) · [数据与基础软件产品 TOP 15](https://static001.geekbang.org/infoq/e1/e1ff87da51439bd4daf356296829f3e3.png)
- **2026 · DataFlow、DataFlex** — [青年开源专项基金种子计划（第二批）](https://mp.weixin.qq.com/s/CT0kThW7ZIWLqSn9b-DT1Q) · [入选重点级项目](https://www.metax-tech.com/ndetail/12707.html)
- **2026 · DataFlow-Agent** — 上海开源软件应用创新大赛 · 开源 AI 工具赛道 · [一等奖](https://www.oschina.net/os2026/winners)
- **2026 · DataFlow-Agent** — 世界人工智能开源大赛（GOAI）· 新智基座（Agent Infra） · [冠军](https://www.goaihz.com/news/zongjuesaibanjiang)
- **2026 · 超大规模跨模态人工智能应用平台** — 广东省科技进步奖（2025 年度） · [科技进步特等奖](https://ep.ycwb.com/epaper/ycwb/html/2026-10/28/content_2975_770267.htm)
- **2026 · K12-KGraph** — MinerU 前沿语料与数据智能挑战赛 · AGI4S 前沿语料赛道 · [二等奖](https://github.com/haolpku/K12-KGraph)
- **2025 · DataFlow** — 语言与智能技术竞赛（LIC）· 智源研究院赛道二 · [一等奖](https://github.com/OpenDCAI/DataFlow#-11-awards--achievements)
- **2025 · SeePhys 多模态物理推理** — [ICML 2025 AI for Math 挑战赛 · 图示与表达式物理推理赛道](https://sites.google.com/view/ai4mathworkshopicml2025/awards) · [冠军](https://github.com/user-attachments/assets/8f28e0fe-c883-42c0-b224-3693f6281a14)
- **2024 · Angel** — 世界互联网大会 · Angel 大规模机器学习平台关键技术与应用 · [领先科技奖](https://cn.wicinternet.org/2024-11/25/content_37698618.htm)
- **2023 · 河图（Hetu）** — 国际测试委员会（BenchCouncil） · [世界开源杰出成果 TOP 100](https://www.scholat.com/orgPost.html?id=1632)
- **2023 · Angel** — 中国电子学会 · 面向大规模数据的 Angel 机器学习平台关键技术及应用 · [科技进步一等奖](https://www.cie.org.cn/list_43/12219.html)
- **2022 · Angel Graph** — [中国国际大数据产业博览会（数博会）](https://mp.weixin.qq.com/s/TlNywcR4pCl1c84KLTpeNA) · [领先科技成果奖](https://cloud.tencent.com/developer/article/2013088)

个人荣誉
------

- **2026** · 国家级青年人才
- **2026** · 北京大学博雅青年学者
- **2026** · [浦江青年学者](https://www.shlab.org.cn/news/5444242)
- **2026** · [智源学者](https://kw.beijing.gov.cn/xwdt/kcyx/xwdtshgg/202602/t20260212_4510418.html)
- **2025** · [ACM SIGMOD 中国新星奖](https://china.acm.org/awards.html)
- **2025** · [高科技创新计划青年人才支持项目](https://www.sme-gov.cn/beijing-news-64898.html)
- **2025** · [华为火花奖](https://news.qq.com/rain/a/20250710A03JS700)
- **2024** · [北京大学未名青年学者](https://www.pku.edu.cn/)
- **2023** · [中国人工智能学会优秀博士学位论文奖](https://caai.cn/index.php?s=/home/article/detail/id/3463.html)
- **2023** · [北京市优秀博士学位论文奖](https://mp.weixin.qq.com/s/nCAuWHX3AlTkMIJL83DVzw)
- **2023** · [IVADO 博士后奖学金，加拿大](https://ivado.ca/en/research-community/)
- **2022** · [世界人工智能大会云帆奖](https://mp.weixin.qq.com/s/Lecza9L8zgZYDPdKpkP2XA)
- **2022** · [北京大学优秀博士学位论文奖](https://grs.pku.edu.cn/xwgz11/xxgk11/xwsy111/364670.htm)（计算机软件与理论专业唯一获奖者）
- **2022** · [北京大学五四奖章](https://mp.weixin.qq.com/s/AbqR2yFyduYn2PcZYbhXww)候选人（每院推荐 1 人）
- **2021** · [Apple Scholar in AI/ML](https://machinelearning.apple.com/updates/apple-scholars-aiml-2021)（中国 1 人，全球 15 人）
- **2021** · [北京大学年度人物](https://mp.weixin.qq.com/s/zEcwHYsjqLhTsCDTnS-fsA)候选人（信息科学技术学院 1 人，全校 42 人）
- **2021、2019** · 国家奖学金（前 1%）
- **2021** · [百度奖学金](http://scholarship.baidu.com/)提名（全球 20 人）

### 论文奖

- **2024** · [CIKM 最佳学生长文奖](https://cikm2024.org/)
- **2023** · [APWeb-WAIM 最佳论文亚军奖](http://www.apweb-waim2023.com/)
- **2022** · [WWW 最佳学生论文奖](https://www2022.thewebconf.org/awards/)（1/1822，中国第二篇获此奖的论文）
  
Selected Competitions
------
1. Outstanding Winner of the [openGCC contest](https://mp.weixin.qq.com/s/8JX5ymkUt5MvDcHLOjB3Xw) in CCF ChinaSoft **(1/3814)**, 2021
1. Rank \#1 in [Open Graph Benchmark](https://ogb.stanford.edu/docs/leader_nodeprop/\#ogbn-mag), 2021
1. Outstanding Winner of the BDIC Big Data Competition **(1/575)**, 2018

教学与学生培养
------

新开研究生课程《以数据为中心的机器学习》和面向低年级本科生的《数据科学导引 B》，每门课每学期 48 学时，累计授课 4 门次，共 192 学时。研究生课程教材[《大模型数据：原理、技术与实战》](/#books)随课程内容持续更新。

### 主持的校级教学建设项目

- **2025** · 《数据科学导引 B》，北京大学本科教学改革项目
- **2024** · 《基于大模型的数据科学课程建设》，北京大学第四批人工智能助推课程建设项目

### 学生荣誉与代表性成果

所指导的学生多次获得北京大学博士生校长奖学金和国家奖学金。

- **2026** · 博士生徐明皓获[首届腾讯青云奖学金](https://mp.weixin.qq.com/s/3hHWkPc75njWA-R5GNAQyg)。
- **2026** · 强美伊、梁昊、徐畅凭 DataFlow-Agent 获[世界人工智能开源大赛（GOAI）冠军](https://developer.aliyun.com/article/1781652)。
- **2025** · 博士生张桓耀入选[中国科协青年科技人才培育工程博士生专项计划](https://rczx.cast.org.cn/sy/zxdt/art/2025/art_f0ca9fedbf1ee0cd2313b2969e979880.html)。
- **2025** · 梁昊等获 [ICML 多模态物理推理挑战赛冠军](https://arxiv.org/abs/2509.06079)。
- **2024** · 硕士生江威等关于城市流量预测的研究获 [CIKM 最佳学生长文奖](https://arxiv.org/abs/2407.13605)。

学术兼职
------

- 北京中关村学院，[兼职博导 &amp; 项目负责人](https://www.bza.edu.cn/faculty)
- 北京中关村学院&amp;腾讯联合实验室，数据方向负责人
- [数据智能与安全北京市重点实验室](https://ss.pku.edu.cn/xwzx/xwdt/9e09b93806b4418aa49ec0ebaed0b8e4.htm)，研究员
- [高可信软件技术教育部重点实验室](https://hcst.pku.edu.cn/jgry/rydw.htm#:~:text=%E5%BC%A0%E6%96%87%E6%B6%9B)，研究员
- [北大-腾讯大模型数据联合实验室](https://kjkfb.pku.edu.cn/xtcx/xqhz1/lhyfpt.htm#:~:text=%E8%85%BE%E8%AE%AF%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%95%B0%E6%8D%AE%E8%81%94%E5%90%88%E5%AE%9E%E9%AA%8C%E5%AE%A4)，主任

Selected Program Committee Member and Reviewer
------
- **Database and Data Management**: 
   - ICDE 2023
   - DASFFA 2022
   - VLDBJ 2022, 2023
- **Machine Learning**: 
   - ICML 2021, 2022, 2023
   - NeurIPS 2022, 2023
   - ICLR 2024
   - JMLR 2023
   - Machine Learning 2023
   - LoG 2024
- **Data Mining**: 
   - SIGKDD 2021, 2022, 2023
   - SDM 2024
   - WWW 2022
   - DASFFA 2022, 2023, 2024
   - IEEE TKDE 2022
   - IEEE TNNLS 2022
   - PAKDD 2023, 2024
- **Others**: 
   - ICCV 2023
   - CVPR 2023, 2024
   - SCIS 2023

  
Invited Talks
------
I am happy to give a talk if you are interested in my work. 😊  
  
1. Model Degradation Hinders Deep Graph Neural Networks.<br>
  KDD'22, 2022. 08 <br>
1. Graph Attention Multi-Layer Perceptron.<br>
  KDD'22, 2022. 08 <br>
1. NAFS: A Simple yet Tough-to-beat Baseline for Graph Representation Learning.<br>
  AI Time [[News](https://mp.weixin.qq.com/s/L8x-2_D6W5JpmsCy_8ZOKQ)]<br>
  ICML'22, Virtual, 2022. 07 <br>
  Jiqizhixin, Virtual, 2022. 07 [[News](https://mp.weixin.qq.com/s/ymwyJuQvnpYIVjFuNT3fuQ)][[Slides](https://github.com/zwt233/Talks/blob/main/Sharing/NAFS-ICML-0716.pdf)] <br>
1. Deep and Flexible Graph Neural Architecture Search.<br>
  ICML'22, Virtual, 2022. 07 <br>
  Jiqizhixin, Virtual, 2022. 07  <br>
1. Towards Large Scale Graph Learning: Data, Model and System.《大规模图学习：数据、模型与系统》<br>
  THU, Virtual, 2023.02  <br> 
  PKU, Virtual, 2023.02  <br>
  SUSTech, 2023.01  <br>
  HKUST (Guang Zhou), Virtual, 2022.04 [[News](https://mp.weixin.qq.com/s/BNUT9Q4UPMi9cGREOARS9w)] <br>
  Stanford, Virtual, 2021.11  <br>
  Mila, Virtual, 2021.9  <br>
1. Towards Automated Graph Learning. 《自动化图机器学习》 [[Doc](https://github.com/zwt233/Talks/blob/main/Sharing/AutoML-for-Graph-zwt.pdf)] <br>
  HKUST, Virtual, 2022.11[[News](https://mp.weixin.qq.com/s/ro2BUTP0SNPwTOz1pbcdyw)] <br>
  NUDT, Virtual, 2022. 07  <br>
  HUST, 2022. 08 <br>
  Zhejiang University, 2022. 08 <br>
1. Information gain propagation a new way to graph active learning with soft labels. 《软标签场景下的图主动学习》<br>
  AI Time, Virtual, 2022. 06  [[News](https://mp.weixin.qq.com/s/mbirnZPGpQwn6D5j_okeHw)]<br>
  ICLR'22, Virtual, 2022. 04 <br>
1. Data-centric ML on Graph. <br>
  UvA, 2022. 04 <br>
  PKU, 2023.05 <br>
  HKUST, 2023.04 <br>
1. Towards Data-Centric ML.《数据驱动的机器学习》<br>
  Apple research, 2022. 06 <br>
  RUC, 2023.06 <br>
  SEU, 2023.07 <br>
  PKU, 2023.08 <br>
1. valedictorian Speech.《北京大学计算机系2022级毕业生代表致辞》<br>
  CS of PKU, 2022. 06 [[News](https://mp.weixin.qq.com/s/05TJIrxMcBeDnXoCvYnXbg)] <br>
1. PaSca: a graph neural architecture search system under the scalable paradigm. 《可扩展性的图神经结构搜索系统》<br>
  DGL Team, Amazon, Virtual, 2022.07 <br>
  CSU, Virtual, 2022. 07  <br>
  CCF, Virtual, 2022.06 [[News](https://www.ccf.org.cn/Media_list/xsfh/2022-06-23/764709.shtml)] [[Slides](https://github.com/zwt233/Talks/tree/main/Sharing/CCF-PaSca.pdf)]<br>
  DataFun, Virtual, 2022.06 [[Slides](https://github.com/zwt233/Talks/tree/main/Sharing/0625-DataFun-PaSca.pdf)]<br>
  MLNLP, Virtual, 2022.06 [[News](https://mp.weixin.qq.com/s/3ff5BujHTIGl1jhHe7PTNA)][[Slides](https://github.com/zwt233/Talks/tree/main/Sharing/0625-MLNLP-PaSca.pdf)][[Video](https://www.bilibili.com/video/BV1dv4y1M7hq)]<br>
  InfoQ, Tencent Cloud, Virtual, 2022.06 [[News](https://mp.weixin.qq.com/s/2gg1jRnd1is9IvmFu0hyNQ)]<br>
  WWW’22, Virtual, 2022.04 [[Slides](https://github.com/zwt233/Talks/tree/main/Sharing/WWW22-PaSca.pdf)]<br>
  Data Platform, Tencent, Virtual, 2022.05 <br>
1. Towards Large-scale Graph Machine Learning. 《大规模图机器学习》 [[Doc](https://github.com/zwt233/Talks/blob/main/Sharing/Scalable-GNN-zwt.pdf)] <br>
  HKUST, Virtual, 2022. 08 (In Preparing)  <br> 
  LOGs, Virtual, 2022. 07 [[Video](https://www.bilibili.com/video/BV1GY4y1w736?spm_id_from=333.999.0.0&vd_source=3b29bfbd33d11edf0e22864d965c6699)]  <br> 
1. How to Do Research? 《浅谈科研》<br>
  Apple Research, Virtual, 2021.12 <br>
  PKU, Virtual, 2021.12 [[News-1](https://mp.weixin.qq.com/s/vgmymt_tmAjAVxnuPPfFxQ), [News-2](https://cs.pku.edu.cn/info/1020/3199.htm)] [[Slides](https://github.com/zwt233/Talks/blob/main/Sharing/How-to-Do-Research.pdf)]<br>
  
1. The Scalability of Large-scale Graph Machine Learning.《大规模图机器学习的可扩展性》<br>
  Tencent Big Data, Virtual, 2022.04 <br>
  NeurIPS, Virtual, 2021.12 <br>
  4Paradigm, Virtual, 2021.12 <br>
  AI Drive, 2021.12 [[Video](https://www.bilibili.com/video/BV1sR4y1x7qb?p=1&share_medium=android&share_plat=android&share_session_id=67ffcc9e-d9eb-4e93-a465-ddfd81162842&share_source=WEIXIN&share_tag=s_i&timestamp=1639559499&unique_k=quVdvTS)] [[News](https://mp.weixin.qq.com/s/CVnhxQEFYdI-hsWQma-kLA)] [[Slides](https://github.com/zwt233/Talks/blob/main/Sharing/AI-Drive-NDLS.pdf)]<br>
1. RIM: Reliable Influence-based Active Learning on Graphs.<br>
  NeurIPS, Virtual, 2021.12 <br>
  NeurIPS MeetUp China, 2021.12 [[News](https://mp.weixin.qq.com/s/VhjB8hOqbaS3gQJp6YuKGQ)] [[Slides](https://github.com/zwt233/Talks/blob/main/Sharing/RIM_Poster.pdf)]<br>
1. A survey of GNN system.《GNN系统调研》<br>
  Tencent, Virtual, 2021.12  [[Slides](https://github.com/zwt233/Talks/blob/main/Sharing/datafun-GAMLP.pdf)]<br>

1. Graph Attention Multi-Layer Perceptron.《图注意力多层感知器》<br>
  DataFun, Virtual, 2021.10 [[News](https://mp.weixin.qq.com/s/G--7PlJ9rsTl3bnSSGmbCQ)] [[Slides](https://github.com/zwt233/Talks/blob/main/Sharing/datafun-GAMLP.pdf)]<br>
