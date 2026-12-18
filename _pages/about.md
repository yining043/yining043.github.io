---
permalink: /
title: "About Me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hi, I am a Postdoctoral Associate at [MIT](https://www.mit.edu/)'s [Laboratory for Information and Decision Systems (LIDS)](https://lids.mit.edu/) since Aug 2024, mentored by [Prof. Cathy Wu](http://www.wucathy.com/). Previously, I was a Research Fellow at Nanyang Technological University (NTU), supervised by [Prof. Jie Zhang](https://personal.ntu.edu.sg/zhangj/). I obtained my Ph.D. in Industrial Systems Engineering at National University of Singapore (NUS) in 2024, where I am honored to be advised by [Prof. Yeow Meng Chee](https://ymchee66.github.io/home/).
<!-- I was mentored by [Prof. Zhiguang Cao](https://zhiguangcaosg.github.io/).  -->
<!-- I received my B.E. from South China University of Technology (SCUT) in 2019, advised by [Prof. Yuejiao Gong](https://scholar.google.com/citations?user=Mi0Zu3IAAAAJ&hl=en). -->

I work at the intersection of **AI** and **Optimization**, aiming to enable next-generation high-performance, autonomous, and trustworthy decision intelligence at scale. I research both end-to-end machine learning and deep reinforcement learning approaches, as well as hybrid approaches that combine ML with structured domain knowledge to preserve reliability while eliminating decision bottlenecks. Recently, I study how LLM agents self-evolve, coordinate, and align with human preferences, to democratize decision workflows, from modeling and solving to decision interpretation and drive AI4Science in optimization and decision science. I target applications across both *AI for Optimization* (resilient logistics, sustainable cities, AI4Science) and *Optimization for AI* (physical robotics coordination, data center resource scheduling).

I have published 40+ papers in top-tier conferences and journals (multiple oral and spotlight presentations), serve as an **Area Chair (AC) for NeurIPS, ICLR, and ICML**, and have received Top AC and multiple Best Reviewer awards. I also collaborate with industry partners including [NVIDIA](https://www.nvidia.com/en-us/), [Amazon](https://www.amazon.com/), [Microsoft Research](https://www.microsoft.com/en-us/research/), [Symbotic](https://www.symbotic.com/), [Routific](https://www.routific.com/) and [Grab (SG)](https://www.grab.com/sg/). 


Welcome to see my [publications](https://yining043.github.io/publications/), [fundings](https://yining043.github.io/fundings/), [services](https://yining043.github.io/service/), [experience](https://yining043.github.io/experience/), and [honors & awards](https://yining043.github.io/honors/). Drop me an email if you’d like to **collaborate or discuss** with me! You may approach me at:
* **Office**: 45-611, 51 Vassar St, Cambridge, MA 02139 
* **E-mail**: yiningma [at] mit [dot] edu

💡 Research Interests
-----

<!-- My research focuses on **AI for Optimization and Decision Intelligence**, which asks: *how can AI learn to optimize complex decision-making systems at scale towards decision intelligence?*  -->

**Research Directions** 🔥
- **<font color='2d57d1'>Neural Combinatorial Optimization (NCO)</font>** - establishing principled ML methodologies towards foundation models for optimization, addressing core bottlenecks in representation learning, efficient training and inference, combinatorial action spaces, hard constraints, reliable generalization, complex real-world conditions and interpretability;

- **<font color='2d57d1'>Learning-Guided Optimization (LGO)</font>** - injecting ML guidance into SoTA decision and planning algorithms, such as Operations Research (OR) algorithms, to break key decision bottlenecks while preserving structured domain knowledge and reliability, towards the future paradigms of co-evolving rule-based and learned decision intelligence;
- **<font color='2d57d1'> Trustworthy Self-Evolving AI Agents</font>** - building LLM agents that can self-evolve, coordinate, and align with human preferences, to democratize decision-making workflows and accelerate research beyond what humans can achieve alone, driving scientific discovery in optimization and decision science at scale.
- **<font color='2d57d1'> Killer Applications in "AI for CO" and "CO for AI"</font>** - driving our methods with real-world impact from both directions: *AI for CO* for societal applications such as resilient logistics networks and sustainable cities, and *CO for AI* for optimziing (physical) AI/ML systems.
<!-- - **<font color='2d57d1'>Survey, Benchmark & Open-source Library</font>** - [IET Review](https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/cim2.12072) (survey of NCO through 2023), [MetaBox-v2](https://github.com/MetaEvo/MetaBox) (benchmark of learning-guided MetaBBO), [RL4CO](https://github.com/ai4co/rl4co) (library of RL for COP) -->

**Research Keywords** 🔥
- **AI**: Reinforcement Learning, Representation Learning, LLM Agents, Self-Evolving Agents, Recursive Self-Improvement (RSI), Trustworthy and Interpretable AI;
- **Optimization**: NCO, LGO, Mixed-Integer Linear Programming (MILP), Constrained & Stochastic Optimization, GPU-Accelerated Optimization, Agent-based Simulation;
- **Application**: Physical AI Systems (e.g., *manufacturing, warehouses, robotics*), Efficient AI Systems (e.g., *LLM RFT*, *data centers*), Resilient Logistics Networks (e.g., *ports, airports, supply chains*), Sustainable Cities (e.g., *cooling, congestion pricing, transit planning*).

📄 Selected Publications
-----

Representative publications († corresponding author). See all publications [here](https://yining043.github.io/publications/).

<style>
.sp-list { display: flex; flex-direction: column; gap: 14px; margin: 0.6em 0 1.2em; }
.sp-card { display: flex; gap: 18px; }
.sp-thumb { flex: 0 0 270px; height: 185px; background: #fff; border: 1px solid #e1e7f0; border-radius: 4px; display: flex; align-items: center; justify-content: center; overflow: hidden; }
.sp-thumb img { max-width: 100%; max-height: 100%; object-fit: contain; margin: 0; }
.sp-body { flex: 1; min-width: 0; font-size: 0.82em; line-height: 1.45; }
.sp-title { font-weight: 700; font-size: 1.08em; color: #1f2a44 !important; text-decoration: none !important; }
.sp-title:hover { text-decoration: underline !important; }
.sp-authors { margin: 3px 0; color: #444; }
.sp-venue-line { font-size: 0.9em; }
.sp-venue { font-style: italic; color: #2d57d1; }
.sp-badge { display: inline-block; margin-left: 6px; padding: 0 7px; border-radius: 3px; background: #fdecea; color: #e24721; font-size: 0.9em; font-weight: 600; font-style: normal; }
a.sp-badge { color: #e24721 !important; text-decoration: none !important; }
a.sp-badge:hover { text-decoration: underline !important; }
.sp-links .sp-badge { margin-left: 0; margin-right: 6px; }
.sp-tags span { display: inline-block; padding: 1px 7px; margin: 6px 4px 0 0; border-radius: 3px; font-size: 0.85em; }
.sp-tag-m { background: #e6edfb; color: #2d57d1; }
.sp-tag-a { background: #e5f3ec; color: #2e8b57; }
.sp-links { margin-top: 6px; }
.sp-links a { margin-right: 12px; }
.sp-media { margin-top: 8px; padding-top: 6px; border-top: 1px solid #dbe3ef; color: #555; }
.sp-media a { margin-right: 8px; }
@media (max-width: 600px) {
  .sp-card { flex-direction: column; }
  .sp-thumb { flex-basis: auto; width: 100%; height: 220px; }
}
</style>

<div class="sp-list">
  <div class="sp-card">
    <div class="sp-thumb"><img src="/images/selected/l2seg.gif" alt="L2Seg overview figure"></div>
    <div class="sp-body">
      <a class="sp-title" href="https://arxiv.org/abs/2507.01037">Learning to Segment for Vehicle Routing Problems</a>
      <div class="sp-authors">Wenbin Ouyang, Sirui Li, <strong>Yining Ma</strong>†, Cathy Wu</div>
      <div class="sp-venue-line"><span class="sp-venue">International Conference on Learning Representations (ICLR)</span>, 2026</div>
      <div class="sp-tags"><span class="sp-tag-m">LGO</span><span class="sp-tag-a">VRP</span></div>
      <div class="sp-links"><a href="https://github.com/mit-wu-lab/learning-to-segment">💻 Code &amp; Paper</a><span class="sp-badge">Oral (top 1%)</span></div>
    </div>
  </div>
  <div class="sp-card">
    <div class="sp-thumb"><img src="/images/selected/symbotic.gif" alt="L-RH-PP warehouse robots"></div>
    <div class="sp-body">
      <a class="sp-title" href="https://arxiv.org/abs/2603.23838">Learning-Guided Prioritized Planning for Lifelong Multi-Agent Path Finding in Warehouse Automation</a>
      <div class="sp-authors">Han Zheng, <strong>Yining Ma</strong>†, Brandon Araki, Jingkai Chen, Cathy Wu</div>
      <div class="sp-venue-line"><span class="sp-venue">Journal of Artificial Intelligence Research (JAIR)</span>, 2026</div>
      <div class="sp-tags"><span class="sp-tag-m">LGO</span><span class="sp-tag-a">MAPF</span></div>
      <div class="sp-links"><a href="https://arxiv.org/abs/2603.23838">💻 Code &amp; Paper</a><a class="sp-badge" href="https://news.mit.edu/2026/ai-system-keeps-warehouse-robot-traffic-running-smoothly-0326">MIT News</a><a class="sp-badge" href="https://www.symbotic.com/blog/the-bottleneck-for-dense-storage-isnt-robot-performance-its-the-traffic/">Symbotic CTO Blog</a></div>
    </div>
  </div>
  <div class="sp-card">
    <div class="sp-thumb"><img src="/images/selected/epb.gif" alt="EPB overview figure"></div>
    <div class="sp-body">
      <a class="sp-title" href="https://arxiv.org/abs/2606.19741">Interpreting Neural Combinatorial Optimization via Evolving Programmatic Bottlenecks</a>
      <div class="sp-authors">Haocheng Duan, Yuxin Guo, Jieyi Bi, Anqi Xie, Sirui Li, <strong>Yining Ma</strong>†, Cathy Wu</div>
      <div class="sp-venue-line"><span class="sp-venue">Advances in Neural Information Processing Systems (NeurIPS)</span>, 2026</div>
      <div class="sp-tags"><span class="sp-tag-m">LLM</span><span class="sp-tag-m">NCO</span><span class="sp-tag-a">Interpretability</span></div>
      <div class="sp-links"><a href="https://github.com/HaochengDuan/EPB">💻 Code &amp; Paper</a></div>
    </div>
  </div>
  <div class="sp-card">
    <div class="sp-thumb"><img src="/images/selected/car.gif" alt="CaR overview figure"></div>
    <div class="sp-body">
      <a class="sp-title" href="https://github.com/jieyibi/CaR-constraint">Towards Efficient Constraint Handling in Neural Solvers for Routing Problems</a>
      <div class="sp-authors">Jieyi Bi, Zhiguang Cao, Jianan Zhou, Wen Song, Yaoxin Wu, Jie Zhang, <strong>Yining Ma</strong>†, Cathy Wu</div>
      <div class="sp-venue-line"><span class="sp-venue">International Conference on Learning Representations (ICLR)</span>, 2026</div>
      <div class="sp-tags"><span class="sp-tag-m">NCO</span><span class="sp-tag-a">Constraint Handling</span></div>
      <div class="sp-links"><a href="https://github.com/jieyibi/CaR-constraint">💻 Code &amp; Paper</a></div>
    </div>
  </div>
  <div class="sp-card">
    <div class="sp-thumb"><img src="/images/selected/neuopt.gif" alt="NeuOpt overview figure"></div>
    <div class="sp-body">
      <a class="sp-title" href="https://github.com/yining043/NeuOpt">Learning to Search Feasible and Infeasible Regions of Routing Problems with Flexible Neural k-Opt</a>
      <div class="sp-authors"><strong>Yining Ma</strong>, Zhiguang Cao, Yeow Meng Chee</div>
      <div class="sp-venue-line"><span class="sp-venue">Advances in Neural Information Processing Systems (NeurIPS)</span>, 2023</div>
      <div class="sp-tags"><span class="sp-tag-m">NCO</span><span class="sp-tag-a">VRP</span></div>
      <div class="sp-links"><a href="https://github.com/yining043/NeuOpt">💻 Code &amp; Paper</a><span class="sp-badge">Cited 150+</span></div>
    </div>
  </div>
  <div class="sp-card">
    <div class="sp-thumb"><img src="/images/selected/dact.png" alt="DACT overview figure"></div>
    <div class="sp-body">
      <a class="sp-title" href="https://github.com/yining043/VRP-DACT">Learning to Iteratively Solve Routing Problems with Dual-Aspect Collaborative Transformer</a>
      <div class="sp-authors"><strong>Yining Ma</strong>, Jingwen Li, Zhiguang Cao, Wen Song, Le Zhang, Zhenghua Chen, Jing Tang</div>
      <div class="sp-venue-line"><span class="sp-venue">Advances in Neural Information Processing Systems (NeurIPS)</span>, 2021</div>
      <div class="sp-tags"><span class="sp-tag-m">NCO</span><span class="sp-tag-a">VRP</span></div>
      <div class="sp-links"><a href="https://github.com/yining043/VRP-DACT">💻 Code &amp; Paper</a><span class="sp-badge">Cited 300+</span></div>
    </div>
  </div>
</div>


🎉 News
-----
<font color='e24721'>I'm on the job market! Please contact me if you know of any suitable positions!</font>
<style>
.hide-scrollbar::-webkit-scrollbar {
    display: none;
}
.hide-scrollbar {
    -ms-overflow-style: none;  /* IE and Edge */
    scrollbar-width: none;     /* Firefox */
}
</style>

<div class="hide-scrollbar" style="height: 800px; overflow-y: auto; padding: 0px; border: 1px solid #ffffff; border-radius: 8px; background-color: #ffffff;" markdown="1">

* [12/2026] Two papers are accepted by ICLR 2027: L-IR (LGO speeds up MILP Feasibility Relaxation by 2-6x) and HA (hierarchical anisometric positional encoding for NCO solvers).
* [11/2026] Two papers are accepted by KDD 2027: ACRL (curriculum RL for coverage path planning) and MT-L2S (towards foundation search models for routing problems).
* [11/2026] I gave a talk titled "*Can AI Make Combinatorial Optimization Smarter and 10x Faster?*" at INFORMS annual meeting 2026.
* [10/2026] I will serve as an Area Chair for ICML 2027.
* [10/2026] 🎉 I am recognized as a **Top Area Chair** for NeurIPS 2026!
* [10/2026] I will organize the Workshop on Trustworthy AI for CO at ACM TRUST 2027.
* [09/2026] Two papers are accepted by NeurIPS 2026: [EPB](https://arxiv.org/abs/2606.19741) (AI agents for NCO interpretability) and [MixRoute](https://arxiv.org/abs/2611.11977) (NCO generalization).
* [09/2026] 🎉 I am awarded the [OpenAI ChatGPT for Academic Researchers](https://openai.com/index/chatgpt-for-academic-researchers/) grant.
* [08/2026] 🎉 I am awarded the [Lambda Research](https://lambda.ai/research) grant.
* [08/2026] I will serve as an Area Chair for ICLR 2027.
* [07/2026] I will serve as a Senior Program Committee (SPC) member for AAAI 2027.
* [06/2026] Two papers are accepted as **Orals** at KDD 2026: [AlphaOPT](https://arxiv.org/abs/2510.18428) (AI agent for MILP formulation) and [DyNACO](https://arxiv.org/abs/2606.04039) (LGO for large-scale ACO).
* [05/2026] 🔥 Our LLM RFT work [METIS](https://arxiv.org/abs/2605.11235) is **deployed** in [Amazon Nova Forge](https://docs.aws.amazon.com/nova/latest/nova2-userguide/nova-reinforcement-fine-tuning.html#nova-rft-adaptive-curriculum)!
<!-- * [05/2026] Two papers are accepted by KDD 2026: [DyNACO](https://arxiv.org/abs/2606.04039) (LGO) and [AlphaOPT](https://arxiv.org/abs/2510.18428) (AI agent). -->
<!-- * [04/2026] One paper is accepted by ICML 2026: [Dual-Attention MILP Backbone](https://arxiv.org/abs/2601.04509) (NCO). -->
* [04/2026] I gave a guest lecture on "*Optimization in the Era of AI*" at [MIT](https://web.mit.edu/1.041/www/schedule/) (see [slides](https://web.mit.edu/1.041/www/lectures/L23-guest-lecture-Yining-Ma-2026sp.pdf)).
* [03/2026] 🎊 Our [L-RH-PP](https://arxiv.org/abs/2603.23838) is featured in [MIT News](https://news.mit.edu/2026/ai-system-keeps-warehouse-robot-traffic-running-smoothly-0326)!
* [03/2026] I will serve as an Area Chair for NeurIPS 2026.
<!-- * [03/2026] We are hosting the [MIT 2026 Summer Research Camp](https://mobility.mit.edu/openings/). Welcome to apply! -->
* [02/2026] Our [L2Seg](https://arxiv.org/abs/2507.01037) is selected as an **Oral** at ICLR 2026!
* [01/2026] Three papers are accepted by ICLR 2026: [L2Seg](https://arxiv.org/abs/2507.01037) (LGO for accelerating routing solvers), [CaR](https://github.com/jieyibi/CaR-constraint) (NCO constraint handling), and [RADAR](https://arxiv.org/abs/2603.03388) (NCO asymmetric representation).
* [01/2026] I am awarded the MIT Kaufman Teaching Certificate (see [reference letter](https://drive.google.com/file/d/1Ch94oB34hzxiZdeL3I8rHbwJUsQJnIYo/view?usp=sharing)).
* [01/2026] One paper is accepted by JAIR: [L-RH-PP](https://arxiv.org/abs/2603.23838) (LGO for resolving robot congestion in automated warehouse), in collaboration with [Symbotic](https://www.symbotic.com/).
<!-- * [01/2026] One paper is accepted by TEVC: [LLaMoCo](https://ieeexplore.ieee.org/document/11359290) (LLM). -->
<!-- * [11/2025] I will organize and serve as a session chair of "AI for Planning and Scheduling" in the International Federation of Operational Research Societies (IFORS), 2026. -->
* [10/2025] 🎉 We are awarded an [AI Singapore](https://aisingapore.org/) grant with MIT, NTU, and SMU (see [news](https://www.linkedin.com/posts/aisingapore_exciting-news-in-ai-research-ensuring-activity-7369580064843190272-6bhL/)).
* [09/2025] Three papers are accepted by NeurIPS 2025: [Probing NCO](https://github.com/123zhangzq/NeurIPS2025_probing/) (NCO interpretability, **Spotlight**), [DesignX](https://arxiv.org/abs/2505.17866) (LGO for evolutionary algorithm design), and [MetaBox-v2](https://github.com/MetaEvo/MetaBox) (LGO benchmark for MetaBBO).
* [09/2025] We organized the [LEAD 2025](https://sites.google.com/view/leadworkshop2025/%E4%B8%BB%E9%A1%B5) workshop (see [recordings](https://sites.google.com/view/leadworkshop2025/%E6%B1%87%E6%8A%A5%E5%B1%95%E7%A4%BA%E6%9F%9C)).
* [06/2025] We released [MetaBox-v2](https://github.com/GMC-DRL/MetaBox) 🚀!
* [05/2025] One paper is accepted as an **Oral** by KDD 2025: [RL4CO](https://arxiv.org/abs/2306.17100) (NCO library).
<!-- * [05/2025] One paper is accepted by ICML 2025: [SHIELD](https://arxiv.org/abs/2506.08424) (NCO). -->
* [04/2025] I will serve as an Area Chair for NeurIPS 2025.
* [04/2025] 🎊 Our [L-RHO](https://github.com/mit-wu-lab/l-rho) is featured on the **front page of MIT.edu** (see [MIT News](https://news.mit.edu/2025/faster-way-solve-complex-planning-problems-0416))!
<!-- * [12/2024] One paper is accepted by ICLR 2025: [L-RHO](https://github.com/mit-wu-lab/l-rho) (LGO). -->
* [12/2024] One paper is accepted as an **Oral** by AAAI 2025: [ConfigX](https://github.com/GMC-DRL/ConfigX) (LGO for evolutionary algorithm configuration).
* [12/2024] We hosted an unofficial L2Opt workshop at NeurIPS 2024 (see [photos](https://www.linkedin.com/posts/yiningma_neurips2024-activity-7275701162157207552-jDEb?utm_source=share&utm_medium=member_ios)).
<!-- * [12/2024] ✈️ I will attend NeurIPS 2024 in Vancouver! -->
<!-- * [11/2024] One paper is accepted by KDD 2025: [RF-MA3S](https://github.com/LiQisResearch/KDD--RF-MA3S) (NCO). -->
* [10/2024] I am selected as a NeurIPS 2024 **Top Reviewer** (main and D&B tracks)!
* [09/2024] One paper is accepted by NeurIPS 2024: [PIP](https://github.com/jieyibi/pip-constraint) (NCO constraint handling).
<!-- * [08/2024] One paper is accepted by TPAMI: [NCS](https://github.com/dtkon/PDP-NCS) (NCO). -->
* [08/2024] I joined [Prof. Cathy Wu](http://www.wucathy.com/)'s group at MIT!
* [07/2024] I am selected as an ICML 2024 **Best Reviewer** (top 3%)!
* [06/2024] We released [RL4CO](https://arxiv.org/abs/2306.17100) 🚀!
<!-- * [05/2024] One paper is accepted by KDD 2024: [Hierarchical TSP Solver](https://www.arxiv.org/abs/2408.03585) (NCO). -->
<!-- * [05/2024] One paper is accepted by ICML 2024: [MVMoE](https://github.com/RoyalSkye/Routing-MVMoE) (NCO). -->
* [05/2024] I was promoted to Research Fellow at NTU.
<!-- * [03/2024] One paper is accepted by TNNLS: [DOMAC](https://github.com/sunjing1102628/DOMAC) (MARL). -->
<!-- * [03/2024] One paper is accepted by SMCA: [RL-DAS](https://ieeexplore.ieee.org/abstract/document/10496708) (LGO). -->
* [02/2024] I gave a talk at MIT, hosted by [Prof. Cathy Wu](http://www.wucathy.com/).
* [02/2024] 🎓 I successfully defended my Ph.D. thesis at NUS!

</div>

<p style="text-align: right; font-size: 0.85em; color: #888; margin-top: 5px;"><em>Scroll inside the box to see more ↑↓</em></p>


<a href="https://info.flagcounter.com/kHt2"><img src="https://s01.flagcounter.com/count2/kHt2/bg_FFFFFF/txt_000000/border_CCCCCC/columns_2/maxflags_10/viewers_0/labels_0/pageviews_0/flags_0/percent_0/" alt="Flag Counter" border="0"></a>

(Last updated October 2026.)