<div align="center">

# Hi there, I'm Haowen Luo (Gewis Lab Lead) 👋

**B.Eng. '27 @ TJCU · Ascend NPU / CANN Kernel & LLM Inference · AI for Science Researcher · Multimodal & CV Architect · Embodied AI on Ascend NPU · Founder @ [GewisLab](https://github.com/GewisLab)**

<p>
  <img src="https://img.shields.io/badge/Open_to_Internships-AI_Infra_%2F_LLM_Inference_%2F_Agents-0A66C2?style=flat-square" alt="Open to Internships" />
  <img src="https://img.shields.io/badge/AI_for_Science-Physics_%2B_DL-6C63FF?style=flat-square" alt="AI4S" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Ascend_NPU-CANN_%2F_Triton-3DDC84?style=flat-square&logo=huawei&logoColor=white" alt="Ascend NPU" />
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA" />
  <img src="https://img.shields.io/badge/VLM-Qwen--VL-FF6D00?style=flat-square" alt="Qwen-VL" />
  <img src="https://img.shields.io/badge/Edge_CV-YOLO-00C853?style=flat-square" alt="YOLO" />
  <img src="https://img.shields.io/badge/Python_%2F_C%2B%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python/C++" />
</p>

<p>
  🏛️ <a href="https://github.com/GewisLab"><b>GewisLab (GitHub)</b></a> ·
  🧭 <a href="https://atomgit.com/GewisLab"><b>AtomGit (Primary)</b></a> ·
  🌐 <a href="https://gitcode.com/GewisLab"><b>GitCode</b></a> ·
  ✉️ <a href="mailto:1832259@aliyun.com"><b>1832259@aliyun.com</b></a>
</p>

</div>

---

I am an undergraduate researcher at **Tianjin University of Commerce (TJCU)** and the founder & lead of **[GewisLab](https://github.com/GewisLab)**, dedicated to exploring the deep integration and engineering deployment of **AI for Science (AI4S)**, **domain-specific Vision-Language Models (VLMs)**, **Edge Computer Vision**, and **Embodied AI on Ascend NPU**. As an open-source community builder, I continuously promote open scientific computing, reproducible deep learning infrastructure, and student developer mentorship.

## 💡 About Me

- 🔬 **AI for Science & Physics Modeling**: Deeply engaged in computational metrology and physical optics simulation; experienced in building PyTorch-based hybrid physics-informed deep learning simulators and benchmark frameworks (e.g., computational metrology for Newton's rings).
- 🧠 **Multimodal LLM Engineering (VLM)**: Focused on fine-tuning and architecture compression of multimodal models such as **Qwen-VL** / **Qwen3.5**; designed two-stage training pipelines, **Mask-Clustering**, and fine-grained texture attention tuning mechanisms.
- 👁️ **Computer Vision & Detection Architecture**: Proficient in architectural customization and lightweight deployment of **YOLO**-family detectors, re-architecting and optimizing models for specialized scenarios such as aerial / UAV object detection.
- 🤖 **Embodied AI & Ascend NPU Adaptation**: Leading non-invasive GPU-to-Huawei Ascend 910B NPU full-stack adaptation for humanoid & legged robots (MuJoCo/RL parity, Triton/ACL kernels, and deterministic-gate engineering loops).
- ⚡ **Ascend NPU Kernels & LLM Inference Optimization**: Adapted **Qwen3.5-0.8B** (GatedDeltaNet + full-attention hybrid) on Huawei Ascend 910 using `torch_npu`, `Triton-Ascend`, and `MindSpeed-MM (FSDP2)` — achieving **~10× Prefill** and **5.8× Decode** kernel speedups vs. eager and **5.2× FSDP2 training speedup**, fixing FlashAttention causal-mask precision and tiling errors, fusing RMSNorm/RoPE/SiLU, and building an OpenAI-compatible serving stack with KV Cache, continuous batching, and MTP speculative decoding (**26–44 tok/s** single-stream, **250k context**; **2026 C4-AI Ascend National Finals 3rd Prize**). Active upstream open-source contributor to **Huawei CANN** (`cann/ops-math`, `cann/ops-test-kit`), fixing operator boundary/precision bugs and testing toolkit issues.
- 🛠️ **Systems Architecture & Automation**: Experienced in clean software architecture design, including an automated streaming typesetting engine for intelligent Word document generation, AI-assisted PDF extraction pipelines, and YAML-driven workflow engines.
- 👥 **Open-Source Community & Lab Leadership**: Founder and Lead of **GewisLab**, bridging the **AtomGit** community with university academic resources; organized data science and AI programming open-source competitions and mentored dozens of young developers in academic and open-source practice.

## 🚀 Featured Projects

### 🏛️ Organization

- **[GewisLab](https://github.com/GewisLab)** ([AtomGit Primary](https://atomgit.com/GewisLab) · [GitCode](https://gitcode.com/GewisLab)) — Open-source AI research lab focusing on AI4S simulation benchmarks, computer vision architecture optimization, domain VLM fine-tuning, and Ascend NPU embodied AI.

### 🛠️ Highlighted Repositories

| Project | Domain | Highlights |
| :--- | :---: | :--- |
| ⚡ **[SciForge-OSS](https://github.com/GewisLab/SciForge-OSS)** | `AI4S` | Discipline-agnostic AI Scientist & data science open-source toolkit: 26-node DAG, modular Agent Skills, MAP-Elites/Co-Scientist loops, formal/statistical gates, and publication-grade figure/LaTeX pipeline. |
| 🤖 **[qyro-ascend](https://github.com/GewisLab/qyro-ascend)** & **[qyro-ascend-loop](https://github.com/GewisLab/qyro-ascend-loop)** | `Embodied AI · NPU` | Full-stack Huawei Ascend 910B NPU adaptation hub (Q1/T1) & Q-Loop federated adversarial/deterministic-gate engineering harness with 6D GPU-to-NPU parity verification. |
| 🔄 **[ouroboros](https://github.com/GewisLab/ouroboros)** | `Data · Pipeline` | Minimal, skill-driven seamless data-flow & conversion pipeline across CSV, JSON, Parquet, Excel, and HDF5 — designed around adaptive, closed-loop modular execution. |
| 🧠 **[qwen3_5_0.8B_ascend](https://github.com/GewisLab/qwen3_5_0.8B_ascend)** ([mirror](https://github.com/hackerjackL/bukesiyi-sciforge)) | `VLM · Ascend` | Qwen3.5-0.8B multimodal model adaptation on Huawei Ascend 910 NPU (~10× Prefill / 5.8× Decode kernel speedups, 5.2× FSDP2 training, KV Cache + MTP decoding at 26–44 tok/s, 250k context) *(2026 C4-AI Ascend National Finals 3rd Prize)*. |
| 🔧 **[Huawei CANN Upstream Contributions](https://gitcode.com/cann)** | `NPU · Open Source` | Upstream PRs to `cann/ops-math` and `cann/ops-test-kit` fixing operator boundary/precision defects and test-kit reliability issues. |
| 👁️ **[SEDS-YOLOv8](https://github.com/hackerjackL/SEDS-YOLOv8)** & **[Newtons_rings](https://github.com/hackerjackL/Newtons_rings)** | `CV · Physics` | Customized YOLO detection architecture for edge/aerial scenarios & PyTorch computational metrology simulation for Newton's rings. |
| 🔬 **[PhyxAl-OSS](https://github.com/GewisLab/PhyxAl-OSS)** | `AI4S · Simulation` | Physics problem visual solver and interactive dynamic simulator with LaTeX derivation and Canvas animations. |

## 📚 Publications & Selected Honors

### Peer-Reviewed SCI Papers
- *Enhanced YOLOv8 for accurate and efficient floating object detection on water surfaces*, **Scientific Reports**, 2nd Author — DOI: [`10.1038/s41598-025-32817-x`](https://doi.org/10.1038/s41598-025-32817-x)
- *Physics-informed computational imaging for Newton's rings: a benchmark and observability analysis*, **Measurement Science and Technology**, 2nd Author — DOI: [`10.1088/1361-6501/ae9b34`](https://doi.org/10.1088/1361-6501/ae9b34)
- *Low-light image enhancement technology based on vision transformer*, **Pattern Analysis and Applications**, 7th Author — DOI: [`10.1007/s10044-026-01756-2`](https://doi.org/10.1007/s10044-026-01756-2)

### Software Copyrights (China)
- Medicinal Herb Image Recognition & Encyclopedia Data Platform V1.0 (`2026SR0492735`)
- Intelligent Inspection & Monitoring System based on SEDS-YOLOv8 V1.0 (`2026SR0418000`)

### Selected Awards
- **2026 China Collegiate Computing Contest (C4-AI, Ascend Track)** — National 3rd Prize / Regional 1st Prize
- **12th National College Physics Experiment Competition (Electromagnetics)** — National 2nd Prize
- **2026 Challenge Cup (TJCU)** — University Grand Prize & 2nd Prize
- **2026 Tianjin Energy Saving & Emission Reduction Competition** — Municipal 1st Prize
- **2024 North China Five-Province Robotics Competition** — Track 1st Prize & Innovation 3rd Prize
- **APMCM** 2nd Prize · **Lanqiao Cup (Python)** 3rd Prize · **CRAIC** Provincial 3rd Prize

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Research Focus** | AI for Science (AI4S) · Multimodal Large Models (VLM) · Edge Computer Vision · Embodied AI |
| **DL & Simulation** | PyTorch · HuggingFace Transformers · vLLM · MuJoCo |
| **Vision & Model Opt** | YOLO Series Customization · Qwen-VL Fine-tuning · Model Compression |
| **Compute & Kernels** | CUDA · Huawei Ascend NPU (CANN / ACL / Triton) · torch_npu · Triton-Ascend · MindSpeed-MM (FSDP2) · Linux |
| **Engineering & Arch** | Python · C++ · REST API · WebSocket · OpenAI-Compatible Serving · YAML Workflow Engine · Open-Source Pipeline Design |
| **Forges & Community** | Git · GitHub · AtomGit · GitCode |

## 🌐 Community & Collaboration

- ✉️ **Open-Source & Academic Collaboration**: Feel free to reach out at **[1832259@aliyun.com](mailto:1832259@aliyun.com)** for collaborations in AI4S, multimodal VLM fine-tuning, computer vision, and Ascend NPU embodied AI.
- 🤝 **Join GewisLab**: Students and developers passionate about deep learning, algorithm engineering, and scientific computing are warmly welcome to join **[GewisLab](https://github.com/GewisLab)** and build high-impact open-source projects together!
- 💼 **Open to Internships (Class of 2027)**: Available for **AI Infra / NPU Kernel / LLM Inference / AI Agent** internships (**Beijing / Remote**).

---

<details>
<summary><b>🇨🇳 中文简介（点击展开 / Click to expand）</b></summary>

### 关于我

我是 **罗浩文（Haowen Luo）**，天津商业大学本科生、**[GewisLab](https://github.com/GewisLab)** 创始人与负责人。致力于探索 **AI for Science (AI4S)**、**领域多模态大模型 (VLM)**、**边缘计算机视觉** 与 **昇腾 NPU 具身智能** 的深度融合与工程落地，同时持续推动科学计算与深度学习技术的开源共享与人才培养。

- 🔬 **AI for Science & 物理建模**：深入计算计量与物理光学仿真，基于 PyTorch 搭建物理机理与深度学习结合的仿真与 Benchmark 评估框架（如牛顿环计算计量等）。
- 🧠 **多模态大模型工程 (VLM)**：专注 Qwen-VL / Qwen3.5 等多模态模型的微调与架构压缩，设计过两阶段训练方案、掩码聚类（Mask-Clustering）与细粒度纹理注意力调优机制。
- 👁️ **计算机视觉与检测架构**：精通 YOLO 系列网络结构改良与轻量化部署，面向航拍/无人机检测等场景进行算法重构与性能优化。
- 🤖 **具身智能与昇腾 NPU 适配**：主导启元机器人（Q1/T1）GPU→昇腾 910B 非侵入式全栈适配与 Q-Loop 门控工程框架。
- ⚡ **昇腾算子、CANN 贡献与论文**：完成 Qwen3.5-0.8B Ascend 910 原生算子适配与推理优化（获 2026 C4-AI 昇腾大赛国赛三等奖），持续向 `cann/ops-math`、`cann/ops-test-kit` 等仓库提交 PR，发表 3 篇 SCI 论文（2 篇二作）。
- 🛠️ **系统架构与自动化开发**：曾设计并实现智能 Word 文档流式排版自动化引擎、PDF 智能解析系统及 YAML 驱动的工作流引擎。
- 👥 **开源社区与实验室管理**：创办并带领 GewisLab，联动 AtomGit 社区与高校资源，策划举办数据科学与 AI 编程开源大赛，指导数十位年轻开发者开展学术与开源实践。

- ✉️ 联系邮箱：[1832259@aliyun.com](mailto:1832259@aliyun.com) · 主仓：[AtomGit / GewisLab](https://atomgit.com/GewisLab) · 镜像：[GitHub / GewisLab](https://github.com/GewisLab)

</details>
