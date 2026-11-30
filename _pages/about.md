---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>


My name is Jingyan Shen. I am a second-year CS Ph.D. student at New York University (Courant Institute), advised by Prof. [Matus Telgarsky](https://cims.nyu.edu/~matus/) and Prof. [Pavel Izmailov](https://izmailovpavel.github.io/). Previously, I earned my dual master degree from Tsinghua University and Columbia University. Prior to this, I completed my Bachelor's degree at Wuhan University, majoring in Statistics. 

I am broadly interested in machine learning and statistics. My current research studies when and why RL-based post-training improves reasoning in large language models. In particular, I am interested in:

- Understanding how reasoning capabilities emerge from pretraining to post-training
- Scalable verification and RL environments
- Continual self-improvement

I am also fortunate to work with many great scholars and mentors, and I’m deeply grateful for their guidance.

<!-- <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->

<!-- # 🗞 News
<div class="scroll-box scroll-box--news" markdown="1">
- *2026.05*: &nbsp;🏅 Selected as an **ICML 2026 Gold Reviewer**.
- *2025.11*: &nbsp;🎉 [MiCRo](https://arxiv.org/pdf/2505.24846) received the **EMNLP 2025 Outstanding Paper Award**!
</div> -->

# Publications

<div class="pub-tabs" role="tablist" aria-label="Publication view">
  <button role="tab" id="tab-selected" aria-controls="panel-selected" aria-selected="true">Selected</button>
  <button role="tab" id="tab-all" aria-controls="panel-all" aria-selected="false">All</button>
</div>

(<sup>†</sup>: equal contribution)

<div class="pub-panel" id="panel-selected" role="tabpanel" aria-labelledby="tab-selected" markdown="1">

<div class='paper-box'>
<div class='paper-box-image'><div><img src='images/papers/endogenous-forgetting.png' alt="Endogenous Forgetting in RL Post-Training" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Endogenous Forgetting in RL Post-Training**  
**Jingyan Shen**, [Stephanie Milani](https://stephmilani.github.io/), [Akshay Krishnamurthy](https://www.microsoft.com/en-us/research/people/akshaykr/), [Jordan T. Ash](https://www.jordantash.com/)  
<span style="color:blue;">Preprint</span> 2026<span class="pc-links"><a href="https://arxiv.org/abs/2611.35529">Paper</a><a href="/projects/endogenous-forgetting/">Website</a></span>

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div><img src='images/papers/understanding-reasoning.png' alt="Understanding Reasoning from Pretraining to Post-Training" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Understanding Reasoning from Pretraining to Post-Training**  
**Jingyan Shen**<sup>†</sup>, [Ang Li](https://leonlixyz.github.io/)<sup>†</sup>, [Salman Rahman](https://salmanrahman.net/), [Yifan Sun](https://yifansun99.github.io/), [Micah Goldblum](https://goldblum.github.io/), [Matus Telgarsky](https://cims.nyu.edu/~matus/), [Pavel Izmailov](https://izmailovpavel.github.io/)  
<span style="color:blue;">NeurIPS</span> 2026; <span style="color:blue;">Pre-to-Post @ NeurIPS</span> 2026 <span style="color:red;">(Oral)</span><span class="pc-links"><a href="https://arxiv.org/abs/2607.16097">Paper</a><a href="https://github.com/pavelslab-nyu/pre2post-chess">Code</a></span>

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div><img src='images/papers/weak-supervision.png' alt="When Can LLMs Learn to Reason with Weak Supervision?" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**When Can LLMs Learn to Reason with Weak Supervision?**  
[Salman Rahman](https://salmanrahman.net/)<sup>†</sup>, **Jingyan Shen**<sup>†</sup>, Anna Mordvina, [Hamid Palangi](https://www.hamidpalangi.com/), [Saadia Gabriel](https://saadiagabriel.com/), [Pavel Izmailov](https://izmailovpavel.github.io/)  
<span style="color:blue;">Preprint</span> 2026<span class="pc-links"><a href="https://arxiv.org/abs/2604.18574">Paper</a><a href="https://salmanrahman.net/rlvr-weak-supervision">Project Page</a></span>

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div><img src='images/papers/micro.png' alt="MiCRo" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**MiCRo: Mixture Modeling and Context-aware Routing for Personalized Preference Learning**  
**Jingyan Shen**<sup>†</sup>, [Jiarui Yao](https://maxwelljryao.github.io/)<sup>†</sup>, [Rui Yang](https://yangrui2015.github.io/)<sup>†</sup>, [Yifan Sun](https://yifansun99.github.io/), Feng Luo, [Rui Pan](https://research4pan.github.io/), [Tong Zhang](https://tongzhang-ml.org/), [Han Zhao](https://hanzhaoml.github.io/)  
<span style="color:blue;">EMNLP</span> 2025 (Main) <span style="color:red;">Outstanding Paper Award 🏆</span><span class="pc-links"><a href="https://arxiv.org/pdf/2505.24846">Paper</a></span>

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'><div><img src='images/papers/data-efficiency-rft.png' alt="Difficulty-targeted Online Data Selection and Rollout Replay" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Improving Data Efficiency for LLM Reinforcement Fine-tuning Through Difficulty-targeted Online Data Selection and Rollout Replay**  
[Yifan Sun](https://yifansun99.github.io/)<sup>†</sup>, **Jingyan Shen**<sup>†</sup>, [Yibin Wang](https://yibinwang.netlify.app/)<sup>†</sup>, [Tianyu Chen](https://tianyucodings.github.io/), [Zhendong Wang](https://zhendong-wang.github.io/), [Mingyuan Zhou](https://mingyuanzhou.github.io/), [Huan Zhang](https://www.huan-zhang.com/)  
<span style="color:blue;">NeurIPS</span> 2025<span class="pc-links"><a href="https://arxiv.org/pdf/2506.05316">Paper</a><a href="https://github.com/ASTRAL-Group/data-efficient-llm-rl">Code</a></span>

</div>
</div>

</div>

<div class="pub-panel" id="panel-all" role="tabpanel" aria-labelledby="tab-all" hidden>
<h3 class="pc-year">2026</h3>
<ul class="pc-list">
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/endogenous-forgetting.png" alt="Endogenous Forgetting in RL Post-Training"></div>
      <span class="pc-venue">Preprint</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/abs/2611.35529">Endogenous Forgetting in RL Post-Training</a>
      <span class="pc-authors"><b>Jingyan Shen</b>, Stephanie Milani, Akshay Krishnamurthy, Jordan T. Ash</span>
      <span class="pc-links"><a href="https://arxiv.org/abs/2611.35529">Paper</a><a href="/projects/endogenous-forgetting/">Website</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/understanding-reasoning.png" alt="Understanding Reasoning from Pretraining to Post-Training"></div>
      <span class="pc-venue">NeurIPS 2026</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/abs/2607.16097">Understanding Reasoning from Pretraining to Post-Training</a>
      <span class="pc-authors"><b>Jingyan Shen</b><sup>†</sup>, Ang Li<sup>†</sup>, Salman Rahman, Yifan Sun, Micah Goldblum, Matus Telgarsky, Pavel Izmailov</span>
      <span class="pc-note">Pre-to-Post @ NeurIPS 2026 · Oral</span>
      <span class="pc-links"><a href="https://arxiv.org/abs/2607.16097">Paper</a><a href="https://github.com/pavelslab-nyu/pre2post-chess">Code</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/benchmark-difficulty.png" alt="Your Benchmark Is an Empirical Measure Over Difficulty"></div>
      <span class="pc-venue">NeurIPS 2026<span class="pc-track">Evaluations and Datasets Track</span></span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/abs/2610.29927">Your Benchmark Is an Empirical Measure Over Difficulty</a>
      <span class="pc-authors">Yifan Sun<sup>†</sup>, Naicheng Yu<sup>†</sup>, Jiawen Gong<sup>†</sup>, <b>Jingyan Shen</b>, Huan Zhang</span>
      <span class="pc-note">Can We Trust AI Evaluation? (TAE) Workshop at NeurIPS 2026</span>
      <span class="pc-links"><a href="https://arxiv.org/abs/2610.29927">Paper</a><a href="https://github.com/ASTRAL-Group/benchmark-difficulty-measure">Code</a><a href="https://benchmark-difficulty-measure.github.io/">Website</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/reasoning-laws.png" alt="When Reasoning Meets Its Laws"></div>
      <span class="pc-venue">NeurIPS 2026</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/pdf/2512.17901">When Reasoning Meets Its Laws</a>
      <span class="pc-authors">Junyu Zhang<sup>†</sup>, Yifan Sun<sup>†</sup>, Tianang Leng<sup>†</sup>, <b>Jingyan Shen</b><sup>†</sup>, Ziyin Liu, Paul Pu Liang, Huan Zhang</span>
      <span class="pc-note">Efficient Reasoning Workshop at NeurIPS 2025 · Oral, Best Paper Nomination</span>
      <span class="pc-links"><a href="https://arxiv.org/pdf/2512.17901">Paper</a><a href="https://lore-project.github.io/">Website</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/robust-cvar.png" alt="Adversarially Robust Control of Conditional Value-at-Risk via Rockafellar-Uryasev Conformal Inference"></div>
      <span class="pc-venue">ICML 2026</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/abs/2606.00320">Adversarially Robust Control of Conditional Value-at-Risk via Rockafellar-Uryasev Conformal Inference</a>
      <span class="pc-authors">Catherine Chen, <b>Jingyan Shen</b>, Zhun Deng, Lihua Lei</span>
      <span class="pc-links"><a href="https://arxiv.org/abs/2606.00320">Paper</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/leanprm.png" alt="LeanPRM: Lean-Grounded Process Supervision for Natural Language Proof Verification"></div>
      <span class="pc-venue">MATH-AI @ NeurIPS 2026</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/html/2610.17697">LeanPRM: Lean-Grounded Process Supervision for Natural Language Proof Verification</a>
      <span class="pc-authors">Rodney Lafuente-Mercado, Salman Rahman, <b>Jingyan Shen</b>, James Shiffer, Saadia Gabriel, Pavel Izmailov</span>
      <span class="pc-links"><a href="https://arxiv.org/html/2610.17697">Paper</a><a href="https://github.com/pavelslab-nyu/LeanPRM">Code</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/data-attribution-survey.png" alt="A Survey of Data Attribution: Methods, Applications, and Evaluation in the Era of Generative AI"></div>
      <span class="pc-venue">JAIR 2026</span>
    </div>
    <div>
      <a class="pc-title" href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5451054">A Survey of Data Attribution: Methods, Applications, and Evaluation in the Era of Generative AI</a>
      <span class="pc-authors">Junwei Deng<sup>†</sup>, Yuzheng Hu<sup>†</sup>, Pingbang Hu<sup>†</sup>, Ting-Wei Li<sup>†</sup>, Shixuan Liu<sup>†</sup>, …, <b>Jingyan Shen</b>, …, Jieyu Zhao, Hanghang Tong, Han Zhao, Jiaqi W. Ma</span>
      <span class="pc-links"><a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5451054">Paper</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/weak-supervision.png" alt="When Can LLMs Learn to Reason with Weak Supervision?"></div>
      <span class="pc-venue">Preprint</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/abs/2604.18574">When Can LLMs Learn to Reason with Weak Supervision?</a>
      <span class="pc-authors">Salman Rahman<sup>†</sup>, <b>Jingyan Shen</b><sup>†</sup>, Anna Mordvina, Hamid Palangi, Saadia Gabriel, Pavel Izmailov</span>
      <span class="pc-links"><a href="https://arxiv.org/abs/2604.18574">Paper</a><a href="https://salmanrahman.net/rlvr-weak-supervision">Project Page</a></span>
    </div>
  </li>
</ul>
<h3 class="pc-year">2025</h3>
<ul class="pc-list">
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/micro.png" alt="MiCRo: Mixture Modeling and Context-aware Routing for Personalized Preference Learning"></div>
      <span class="pc-venue">EMNLP 2025</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/pdf/2505.24846">MiCRo: Mixture Modeling and Context-aware Routing for Personalized Preference Learning</a>
      <span class="pc-authors"><b>Jingyan Shen</b><sup>†</sup>, Jiarui Yao<sup>†</sup>, Rui Yang<sup>†</sup>, Yifan Sun, Feng Luo, Rui Pan, Tong Zhang, Han Zhao</span>
      <span class="pc-note">Outstanding Paper Award 🏆</span>
      <span class="pc-links"><a href="https://arxiv.org/pdf/2505.24846">Paper</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/data-efficiency-rft.png" alt="Improving Data Efficiency for LLM Reinforcement Fine-tuning Through Difficulty-targeted Online Data Selection and Rollout Replay"></div>
      <span class="pc-venue">NeurIPS 2025</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/pdf/2506.05316">Improving Data Efficiency for LLM Reinforcement Fine-tuning Through Difficulty-targeted Online Data Selection and Rollout Replay</a>
      <span class="pc-authors">Yifan Sun<sup>†</sup>, <b>Jingyan Shen</b><sup>†</sup>, Yibin Wang<sup>†</sup>, Tianyu Chen, Zhendong Wang, Mingyuan Zhou, Huan Zhang</span>
      <span class="pc-links"><a href="https://arxiv.org/pdf/2506.05316">Paper</a><a href="https://github.com/ASTRAL-Group/data-efficient-llm-rl">Code</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/conformal-tail-risk.png" alt="Conformal Tail Risk Control for Large Language Model Alignment"></div>
      <span class="pc-venue">ICML 2025</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/abs/2502.20285">Conformal Tail Risk Control for Large Language Model Alignment</a>
      <span class="pc-authors">Catherine Chen, <b>Jingyan Shen</b>, Zhun Deng, Lihua Lei</span>
      <span class="pc-links"><a href="https://arxiv.org/abs/2502.20285">Paper</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/timeinf.png" alt="TimeInf: Time Series Data Contribution via Influence Functions"></div>
      <span class="pc-venue">ICLR 2025</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/pdf/2407.15247">TimeInf: Time Series Data Contribution via Influence Functions</a>
      <span class="pc-authors">Yizi Zhang<sup>†</sup>, <b>Jingyan Shen</b><sup>†</sup>, Xiaoxue Xiong<sup>†</sup>, Yongchan Kwon</span>
      <span class="pc-links"><a href="https://arxiv.org/pdf/2407.15247">Paper</a><a href="https://github.com/yzhang511/TimeInf">Code</a></span>
    </div>
  </li>
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/drm.png" alt="Rethinking Diverse Human Preference Learning through Principal Component Analysis"></div>
      <span class="pc-venue">ACL 2025 Findings</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/pdf/2502.13131">Rethinking Diverse Human Preference Learning through Principal Component Analysis</a>
      <span class="pc-authors">Feng Luo<sup>†</sup>, Rui Yang<sup>†</sup>, Hao Sun, Chunyuan Deng, Jiarui Yao, <b>Jingyan Shen</b>, Huan Zhang, Hanjie Chen</span>
      <span class="pc-links"><a href="https://arxiv.org/pdf/2502.13131">Paper</a><a href="https://github.com/amandaluof/DRMs">Code</a></span>
    </div>
  </li>
</ul>
<h3 class="pc-year">2024</h3>
<ul class="pc-list">
  <li class="pc">
    <div class="pc-side">
      <div class="pc-fig"><img src="images/papers/2d-oob.png" alt="2D-OOB: Attributing Data Contribution through Joint Valuation Framework"></div>
      <span class="pc-venue">NeurIPS 2024</span>
    </div>
    <div>
      <a class="pc-title" href="https://arxiv.org/abs/2408.03572">2D-OOB: Attributing Data Contribution through Joint Valuation Framework</a>
      <span class="pc-authors">Yifan Sun<sup>†</sup>, <b>Jingyan Shen</b><sup>†</sup>, Yongchan Kwon</span>
      <span class="pc-links"><a href="https://arxiv.org/abs/2408.03572">Paper</a><a href="https://github.com/yifansun99/2D-OOB-Joint-Valuation">Code</a></span>
    </div>
  </li>
</ul>
</div>

<!-- 
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)

Yizi Zhang$^\dag$,  **Jingyan Shen**$^\dag$, Xiaoxue Xiong$^\dag$, and Yongchan Kwon

[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div>

- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->

<!-- # 📖 Educations
- *2019.06 - 2022.04 (now)*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2015.09 - 2019.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 

# 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/)-->
