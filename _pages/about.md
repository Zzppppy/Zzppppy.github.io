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

I am a Ph.D. student at **Shanghai Jiao Tong University**, advised by [Prof. Xue Yang](https://yangxue.site/) and [Prof. Junchi Yan](https://scholar.google.com/citations?user=ga230VoAAAAJ&hl=en).

- **Research Interests:** Computer Vision, Multimodal Learning, Generative AI and AI Evaluation
- **Contact:** [peiyuanzhang@sjtu.edu.cn](mailto:peiyuanzhang@sjtu.edu.cn) · [peiyuanzhangwhu@whu.edu.cn](mailto:peiyuanzhangwhu@whu.edu.cn)

# 🔥 News
- *2026.12*: &nbsp;📌 C³-Edit is now available on arXiv.
- *2026.12*: &nbsp;📌 FIRM-Video is accepted by **AAAI**!
- *2026.10*: &nbsp;📌 RISEBench++ is now available on arXiv.
- *2026.03*: &nbsp;📌 FIRM-Reward is now available on arXiv.
- *2026.02*: &nbsp;📌 PWOOD is accepted by **CVPR**!
- *2025.09*: &nbsp;📌 RISEBench is accepted by **NeurIPS DB Track oral _<mark>(Top 0.35%)</mark>_**！
- *2025.05*: &nbsp;📌 PointOBB-v3 is accepted by **IJCV**！
- *2025.02*: &nbsp;📌 Point2RBox-v2 is accepted by **CVPR**！

# 📝 Selected Publications

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Under Review</div>
<img src='images/c3edit.png' alt="C³-Edit" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### C³-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions

**Peiyuan Zhang**, Qiuwei Ren, Xueying Li, Yibo Wang, Wenhui Jin, Hongbo Liu, Ningjing Liu, Xiangyu Zhao, Pengfei Chen, Yu Tian, Shaofeng Zhang, Zhihang Zhong, Xue Yang°

[📄 Paper](https://arxiv.org/html/2612.16893) · [🌐 Project](https://github.com/VisionXLab/C3-Edit)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Under Review</div>
<img src='images/risebench++.png' alt="RISEBench++" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### Reasoning-Informed Visual Editing

Xue Yang°, **Peiyuan Zhang**, Yilun Zhu, Qihao Yang, Mingxin Liu, Xiangyu Zhao, Ziqian Fan, Zhaokai Wang, Yan Li, Yifan Yang, Xu Yang, Xiaosong Jia, Yue Zhou, Zhihang Zhong, Junchi Yan

[📄 Paper](https://arxiv.org/abs/2610.12343) · [🌐 Project](https://github.com/VisionXLab/RISEBench)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Tech Report</div>
<img src='images/youtu-parsing-omni.png' alt="Youtu-Parsing-Omni" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### Youtu-Parsing-Omni: One Encoder, One Schema, Every Modality

**Youtu-Parsing-Omni Team**

[📄 Paper](https://arxiv.org/abs/2610.39301) · [🌐 Project](https://github.com/TencentCloudADP/youtu-parsing/tree/main/youtu_parsing_omni)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">AAAI 2027</div>
<img src='images/firm-video.png' alt="FIRM-Video" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### FIRM-Video: Check Before You Score for Reliable Text-to-Video Reward Modeling

**Peiyuan Zhang**, Xiangyu Zhao, Hongbo Liu, Xiaoxing Hu, Mingxin Liu, Shuran Ma, Yunhang Shen, Jian Hu, Haihan Gao, Haoyu Cao, Xue Yang°

[📄 Paper](https://arxiv.org/abs/2608.21839) · [🌐 Project](https://firm-reward.github.io/)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Under Review</div>
<img src='images/evaomni.png' alt="EvaOmni" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### EvaOmni: An Evidence-Grounded Benchmark for Audio-Visual Reasoning

Xiaoxing Hu^, Wenxi Yao^, Chaoyuan Shi^, Ziqi Ye^, Xiaorong Guo, Peixuan Li, Zhuoran Sun, Ziyang Gong, **Peiyuan Zhang**, Mingxin Liu, Shuran Ma, Hongbo Liu, Xiaomin Yu, Yu Tian, Wentao Wang, Zhenjie Yang, Jian Hu, Yunhang Shen, Haoyu Cao, Xue Yang°

[📄 Paper](https://arxiv.org/pdf/2610.28444) · [🌐 Project](https://xiaoxing2001.github.io/EvaOmni.github.io/)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Under Review</div>
<img src='images/video-ifbench.png' alt="Video-IFBench" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### Video-IFBench: Evaluating Instruction Following of Multimodal LLMs in Video Understanding Scenarios

Hongbo Liu^, Peixian Chen^, Sihan Liu, **Peiyuan Zhang**, Kai Zou, Dian Zheng, Xiaoxing Hu, Yuhao Dong, Mengdan Zhang, Yunhang Shen, Haoyu Cao, Wei Liu, Weibo Gu, Xing Sun, Shengjie Zhao°

[📄 Paper](https://arxiv.org/pdf/2608.25529) · [🌐 Project](https://github.com/Alexios-hub/Video-IFBench)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Under Review</div>
<img src='images/firm.png' alt="FIRM" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### Trust Your Critic: Robust Reward Modeling and Reinforcement Learning for Faithful Image Editing and Generation

Xiangyu Zhao^, **Peiyuan Zhang^**, Junming Lin^, Tianhao Liang^, Yuchen Duan, Changyao Tian, Shengyuan Ding, Yuhang Zang, Junchi Yan, Xue Yang°

[📄 Paper](https://arxiv.org/abs/2603.12247) · [🌐 Project](https://firm-reward.github.io/)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">NeurIPS 2025 Oral</div>
<img src='images/risebench.png' alt="RISEBench" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### Envisioning Beyond the Pixels: Benchmarking Reasoning-Informed Visual Editing

Xiangyu Zhao^, **Peiyuan Zhang^**, Kexian Tang^, Xiaorong Zhu^, Hao Li, Wenhao Chai, Zicheng Zhang, Renqiu Xia, Guangtao Zhai, Junchi Yan, Hua Yang°, Xue Yang°, Haodong Duan°

[📄 Paper](https://arxiv.org/abs/2504.02826) · [💻 Repo](https://github.com/PhoenixZ810/RISEBench)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">CVPR 2026</div>
<img src='images/pwood.png' alt="PWOOD" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### Partial Weakly-Supervised Oriented Object Detection

Mingxin Liu, **Peiyuan Zhang**, Yuan Liu, Wei Zhang, Yue Zhou, Ning Liao, Ziyang Gong, Junwei Luo, Zhirui Wang, Yi Yu, Xue Yang°

[📄 Paper](https://arxiv.org/abs/2507.02751) · [💻 Repo](https://github.com/VisionXLab/PWOOD)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">IJCV 2025</div>
<img src='images/pointobb-v3.png' alt="PointOBB-v3" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### PointOBB-v3: Expanding Performance Boundaries of Single Point-Supervised Oriented Object Detection

**Peiyuan Zhang^**, Junwei Luo^, Xue Yang^, Yi Yu, Qingyun Li, Yue Zhou, Xiaosong Jia, Xudong Lu, Jingdong Chen, Xiang Li, Junchi Yan, Yansheng Li°

[📄 Paper](https://arxiv.org/abs/2501.13898) · [💻 Repo](https://github.com/VisionXLab/PointOBB-v3)

</div>
</div>


<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">CVPR 2025</div>
<img src='images/point2rbox-v2.png' alt="Point2RBox-v2" width="100%">
</div>
</div>

<div class='paper-box-text' markdown="1">

### Point2RBox-v2: Rethinking Point-supervised Oriented Object Detection with Spatial Layout Among Instances

Yi Yu^, Botao Ren^, **Peiyuan Zhang^**, Mingxin Liu, Junwei Luo, Shaofeng Zhang, Feipeng Da, Junchi Yan, Xue Yang°

[📄 Paper](https://arxiv.org/abs/2502.04268) · [💻 Repo](https://github.com/VisionXLab/point2rbox-v2)

</div>
</div>


# 🏅 Honors and Awards

- **2025.11**  "Challenge Cup" National College Student Curricular Academic Science and Technology Works Competition  _<mark>National First Prize</mark>_

- **2025.10**  Lei Jun Scholarship of CS, Wuhan University  _<mark>(Top 1%)</mark>_

- **2025.09**  First-class Scholarship of CS, Wuhan University  _<mark>(Top 5%)</mark>_

- **2025.08**  National College Students Computer System Capability Competition (Xiaomi Cup)  _<mark>National First Prize</mark>_
  
- **……**

# 🎓 Educations
- *2026.09 - Present*, Ph.D. Student, School of Automation and Intelligent Sensing, Shanghai Jiao Tong University

- *2022.09 - 2026.06*, B.S., School of Computer Science, Wuhan University

# 💬 Invited Talks
- Not yet — but my GPU has heard plenty of my research talks. 

# 🧑‍💻 Internships
- *2023.12 - 2025.06*, WHU SkyEarth
- *2025.12 - 2026.10*, Tencent YouTu Lab
- *2026.12 - Now*, KOKONI
