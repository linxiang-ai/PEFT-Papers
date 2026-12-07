# New arXiv PEFT papers — 2026-12-07

_Window: last 7 days. Queries:_
- `parameter-efficient fine-tuning`
- `LoRA fine-tuning`
- `adapter tuning`
- `prompt tuning large language model`
- `low-rank adaptation`

Total new (deduped against papers.json): **43**.

## Candidates

### Where Did the Stability-Plasticity Dilemma Go? Rethinking Continual CLIP Benchmarks
- **Authors**: Yasser Benigmim, Imad Eddine Marouf, Stéphane Lathuilière, Karteek Alahari
- **arXiv**: [2612.07648](http://arxiv.org/abs/2612.07648v1)
- **Published**: 2026-12-04
- **Categories**: cs.CV, cs.LG

> Continual learning with large pre-trained models has converged on parameter-efficient fine-tuning of a nearly frozen model. In open-domain continual learning (ODCL), most methods train one light module per task, which removes forgetting, and route each test image to it, so the stability-plasticity d...

### MOST: Model Merging via Orthogonal Space Transformation
- **Authors**: Hongbo Chen, Zhekai Du, Zhifei Liao, Fengling Li, Jingjing Li
- **arXiv**: [2612.07596](http://arxiv.org/abs/2612.07596v1)
- **Published**: 2026-12-04
- **Categories**: cs.LG

> The proliferation of parameter-efficient fine-tuning (PEFT) methods has made it practical to maintain large collections of task-specific adapters built on a shared backbone. Model merging offers a training-free approach to combining these adapters into a unified model, but is frequently hindered by ...

### Theory of Adaptation and Retention
- **Authors**: Ali Zindari, Rotem Mulayoff, Bruno Loureiro, Sebastian U. Stich
- **arXiv**: [2612.07568](http://arxiv.org/abs/2612.07568v1)
- **Published**: 2026-12-04
- **Categories**: cs.LG

> Fine-tuning (FT) should help a model learn new tasks without losing capabili- ties acquired during pre-training (PT). We develop a theoretical framework for understanding when these two goals can be achieved together. Using a linear prediction model, we first consider the favorable setting where bot...

### Embedding Metagenomes via Parameter-Efficient Fine-Tuning
- **Authors**: Theo Karaboghossian, Yann Chevaleyre, Kaiyuan Gong, Jean-Daniel Zucker
- **arXiv**: [2612.07352](http://arxiv.org/abs/2612.07352v1)
- **Published**: 2026-12-04
- **Categories**: cs.LG

> Predicting clinical conditions from metagenomes typically relies on heuristic pipelines that reconstruct species-level abundance tables from raw reads against DNA reference databases, discarding signal from organisms absent from those databases and from sub-species and gene-level structure. We propo...

### Calibrated Closed-Form Direct Knowledge Editing in Language Models
- **Authors**: Martin Schröder
- **arXiv**: [2612.06650](http://arxiv.org/abs/2612.06650v1)
- **Published**: 2026-12-04
- **Categories**: cs.AI

> BRaiN trains, serves, and edits language models without additional training runs for editing. It writes and erases factual associations, preserves selected behaviour during edits, and transfers knowledge from a fine-tuned model to its base as a compact patch. Each edit uses one least-squares solve p...

### High-Probability Generalization Analysis of LoRA Training by SGD
- **Authors**: Cheng Shou, Yunwen Lei
- **arXiv**: [2612.06649](http://arxiv.org/abs/2612.06649v1)
- **Published**: 2026-12-03
- **Categories**: cs.LG

> We study the optimization and generalization of low-rank adaptation (LoRA) when stochastic gradient descent updates both factors simultaneously on a finite training set. Smoothness of the loss in the weight matrix does not imply global smoothness in the factors, so the analysis must also control the...

### Low-Cost Post-Training for Faster Pointing in Generalist VLMs
- **Authors**: Nikolaj Hindsbo, Tony Lei, Sina Ehsani, Bhanu Pallakonda, Dakshi Goel, Prag Mishra
- **arXiv**: [2612.06627](http://arxiv.org/abs/2612.06627v1)
- **Published**: 2026-12-03
- **Categories**: cs.CV, cs.LG

> Open-weight vision-language models now point well without extra training, but they write each location as digits inside JSON. A single point costs 21 to 28 output tokens, and an agent that clicks or counts pays it on every call. Specialist models write a point in a few tokens, but need millions of t...

### S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models
- **Authors**: Jiahang Bai, Leyang Wang, Zixuan Huang, Wenxuan Guo, Xutao Sun, Kaixi Ying, Xiaowen Qin, Ze Chen, Erjin Zhou, Yixing Gao
- **arXiv**: [2612.06133](http://arxiv.org/abs/2612.06133v1)
- **Published**: 2026-12-03
- **Categories**: cs.AI

> Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during execution, and (2) most demonstrated actions are predictable from the current view al...

### Point Clustering Encoders
- **Authors**: Evangelos Chatzipantazis, Guillem Brasó, Cristiano Saltori, Sérgio Agostinho, Kostas Daniilidis, Aljoša Ošep, Laura Leal-Taixé
- **arXiv**: [2612.06017](http://arxiv.org/abs/2612.06017v1)
- **Published**: 2026-12-03
- **Categories**: cs.CV, cs.AI, cs.RO

> Learning expressive and transferable representations from unstructured 3D data remains a fundamental challenge. Existing backbones rely on symmetric U-Net architectures with large parametric decoders and feature skip connections. While successful in 2D, these designs need rethinking for the 3D domai...

### Frozen Task Modules as Router Views for Rehearsal-Free Class-Incremental Learning
- **Authors**: Haeyong Kang
- **arXiv**: [2612.05306](http://arxiv.org/abs/2612.05306v1)
- **Published**: 2026-12-03
- **Categories**: cs.AI, cs.CV

> Rehearsal-free class-incremental learners often adapt a frozen Transformer with one module per task. Per-task adaptation faces two problems. (1) Routing bound. A wrong task assignment excludes the true class. In an analytic learner, per-task low-rank adaptation improves accuracy by up to 10.33 perce...

### When Does Fine-Tuning Overtake Prompting? An Accuracy and Cost Analysis of Small Language Models on Narrow Tasks
- **Authors**: Urs Spiegelhalter, Jörg K. H. Franke, Frank Hutter
- **arXiv**: [2612.05231](http://arxiv.org/abs/2612.05231v1)
- **Published**: 2026-12-03
- **Categories**: cs.LG

> When small language models (SLMs) are deployed for narrow tasks, adapting them with a small number of labeled samples can substantially improve performance. Three adaptation families compete in this regime: in-context learning (ICL), parameter-efficient fine-tuning, and automatic prompt optimization...

### CORE: Counterfactual Robust Expert Learning for Backdoor-Resilient Continual Learning
- **Authors**: Keyu Lin, Qihe Liu, Fei Ye, Shijie Zhou, JiGuo Yu
- **arXiv**: [2612.05185](http://arxiv.org/abs/2612.05185v1)
- **Published**: 2026-12-03
- **Categories**: cs.LG

> Continual learning enables models to acquire knowledge from sequential tasks while mitigating catastrophic forgetting, yet untrusted training streams expose such systems to persistent backdoor poisoning. Existing offline defenses do not jointly address poisoned-sample isolation, label recovery, know...

### Placement Matters: Retention-Aware Frequency-Support Windows for Fourier-Domain Parameter-Efficient Fine-Tuning
- **Authors**: Likhith Gopisetty
- **arXiv**: [2612.05180](http://arxiv.org/abs/2612.05180v1)
- **Published**: 2026-12-03
- **Categories**: cs.CL, cs.LG

> Parameter-efficient fine-tuning adapts a pretrained model to a new task while keeping its weights frozen, but the adapted model can still lose behavior it had on its pretraining distribution. Fourier-domain adapters such as FourierFT learn a small set of discrete Fourier transform (DFT) coefficients...

### Exploiting Symmetry in Low-Rank Decomposition for LoRA Fusion
- **Authors**: Zaiyi Zheng, Binchi Zhang, Liang Wu, Jundong Li
- **arXiv**: [2612.05001](http://arxiv.org/abs/2612.05001v1)
- **Published**: 2026-12-03
- **Categories**: cs.CL

> Low-Rank Adaptation (LoRA) is widely used to fine-tune Large Language Models across diverse downstream tasks, motivating model fusion as a way to integrate multiple task-specific LoRA adapters into a single model without access to the original training data. Existing LoRA fusion methods, ranging fro...

### EWC-IA3: Adapter Geometry Determines Forgetting in Continual Parameter-Efficient Fine-Tuning
- **Authors**: Xiaoyan Li, Lanpei Li, Massimo Coppola, Vincenzo Lomonaco, Antonio Carta
- **arXiv**: [2612.04849](http://arxiv.org/abs/2612.04849v2)
- **Published**: 2026-12-03
- **Categories**: cs.LG, cs.AI, cs.CV

> Continual PEFT methods often treat forgetting as a standalone problem, adding mechanisms to isolate task updates while largely overlooking adapter parameterization. We find that pretrained models naturally exhibit a diagonal-dominant activation-space Fisher, which should reduce cross-task interferen...

### AdaVGGT: Self-Supervised Test-Time Adaptation of VGGT
- **Authors**: Yao Shan, Xingyu Chen, Yuliang Xiu, Naiyan Wang
- **arXiv**: [2612.03732](http://arxiv.org/abs/2612.03732v1)
- **Published**: 2026-12-02
- **Categories**: cs.CV

> Feed-forward geometry models reconstruct 3D scenes in a single pass, yet their fixed parameters cannot adapt to the video being processed, allowing scene-specific errors to persist and accumulate over long sequences. Traditional per-scene optimization refines camera poses and scene geometry by enfor...

### Fine-Tuning Large Models on Smaller GPUs: Does Streaming the Model One Layer at a Time (Layer-Streamed QLoRA) Match Standard QLoRA?
- **Authors**: Ashwini Mandal, Kashish Bataju, Projan Shakya, Supriya Adhikari, Shreya Shrestha, Kristina Ghimire, Vaghawan Ojha
- **arXiv**: [2612.03585](http://arxiv.org/abs/2612.03585v2)
- **Published**: 2026-12-02
- **Categories**: cs.LG, cs.AI

> Fine-tuning adapts pretrained large language models (LLMs) to specific tasks and domains, but full-parameter fine-tuning requires substantial GPU memory and computational resources. Low-Rank Adaptation (LoRA) addresses this limitation by freezing pretrained weights and learning lightweight low-rank ...

### Radio2Map: Reading 3D Cities from Sparse Radio Measurements with an Image Editor
- **Authors**: Xin Li, Yiyang Zhu, Chau Yuen
- **arXiv**: [2612.03464](http://arxiv.org/abs/2612.03464v1)
- **Published**: 2026-12-02
- **Categories**: cs.CV

> Mapping the buildings of a city from radio measurements is a long-standing goal in wireless sensing. A receiver driven along a few streets records the power of a transmitter, but recovering 3D geometry from such sparse readings is ill-posed, since many different cities fit the same measurements. Mos...

### PRESS-AD: PCA Residuals for Encoder Supervision and Scoring in Few-Shot Industrial Anomaly Detection
- **Authors**: Bang An, Yuhang Liu, Bingyang Guo, Jianing Duan, Haoyuan Li, Ruiyun Yu
- **arXiv**: [2612.03160](http://arxiv.org/abs/2612.03160v1)
- **Published**: 2026-12-02
- **Categories**: cs.CV, cs.AI

> Anomaly supervised few shot industrial anomaly detection aims to detect and localize defects from scarce normal images and pixel-annotated anomalies. With limited supervision, neural detection heads risk overfitting to observed defects, whereas frozen-feature statistical detectors cannot adapt their...

### What Predicts Forgetting in LoRA Fine-Tuning Across Optimizers
- **Authors**: Zhiyong Jin
- **arXiv**: [2612.02912](http://arxiv.org/abs/2612.02912v1)
- **Published**: 2026-12-02
- **Categories**: cs.LG, cs.AI

> Which property of a fine-tuning update determines how much a language model forgets? Recent work argues that the KL divergence from the base model on the new task is the one consistent predictor. We test candidate predictors under a stricter protocol: we change the optimizer while holding task, mode...

### QUOTE: Query-Anchored Unbalanced Optimal Transport for Efficient Video Temporal Grounding
- **Authors**: An Yu, Ting Yu Tsai, Yu-Fan Lin, Zhenfei Zhang, Felix X. -F. Ye, Xin Li, Ming-Ching Chang
- **arXiv**: [2612.02686](http://arxiv.org/abs/2612.02686v1)
- **Published**: 2026-12-01
- **Categories**: cs.CV

> Dense frame sampling improves temporal coverage for video temporal grounding, yet substantially increases the visual-token cost of video large language models, while query-agnostic compression risks diluting query-relevant evidence under tight budgets. We propose QUOTE, a parameter-free Query-Anchor...

### Beyond Reweighting: Architectural Post-Training for Reasoning LLMs
- **Authors**: BoHao Chen
- **arXiv**: [2612.02014](http://arxiv.org/abs/2612.02014v1)
- **Published**: 2026-12-01
- **Categories**: cs.AI

> Adaptation of reasoning language models is dominated by data-driven post-training: parameter reweighting tunes the values of existing parameters and harness adaptation tunes the surrounding scaffold, but neither changes what the model computes. We propose Architectural Post-Training (APT), a post-tr...

### Benchmarking Membership Privacy Risks in Preference-Based LLM Post-Training
- **Authors**: Lorenzo Rossi, Kaif Shaikh, Franziska Boenisch, Adam Dziedzic
- **arXiv**: [2612.02551](http://arxiv.org/abs/2612.02551v1)
- **Published**: 2026-12-01
- **Categories**: cs.CR, cs.LG

> Modern language models are commonly adapted after pretraining to follow instructions, align with user preferences, and improve deployment behavior. Such post-training often relies on preference data from users, annotators, or model interactions, which may contain sensitive prompts, private responses...

### SF-DST: Adapting Vision-Language Models for Anomaly Detection via Asymmetric Modulation and A-LoRA
- **Authors**: Zhipeng Wang, Xiaofei Li, Dong Zhao, Yonghong Song
- **arXiv**: [2612.01552](http://arxiv.org/abs/2612.01552v1)
- **Published**: 2026-12-01
- **Categories**: cs.CV, cs.AI

> Vision-Language Models (VLMs) show great potential for Industrial Anomaly Detection (IAD) but often overlook subtle high-frequency defects due to their semantic bias. Additionally, adapting them with only normal training images risks rank collapse of the low-rank adaptation subspace. To address thes...

### DualSight: Learning to Disentangle Artifact and Semantic Features for Detection of Diffusion-Generated Images
- **Authors**: Ahmed Abdullah, Nikolas Ebert, Oliver Wasenmüller
- **arXiv**: [2612.01533](http://arxiv.org/abs/2612.01533v1)
- **Published**: 2026-12-01
- **Categories**: cs.CV

> Recent advances in AI-based image generation, particularly in diffusion-based methods, have produced powerful and easily-accessible tools that can be exploited for misinformation and fraud. Detecting diffusion-generated and -inpainted images, especially from rapidly evolving latent diffusion models ...

### CoG-Bio:Adapting Vision Foundation Models for Structured Ultrasound Biometry
- **Authors**: Minghao Kong, Rui Zeng, Zirong Liu, Zinan Xiong, Haofei Wang, Jianxin Wu, Jieyun Bai, Rongjie Wang
- **arXiv**: [2612.01347](http://arxiv.org/abs/2612.01347v2)
- **Published**: 2026-12-01
- **Categories**: cs.CV, cs.CE, cs.LG

> Accurate ultrasound biometry underpins fetal growth assessment and cardiac measurement. It requires landmarks that are localized precisely. These landmarks must also form consistent measurement geometry across images. Vision foundation models provide strong general-purpose features, but turning them...

### FedReCall: Recalling Client-Specific Directions in Federated LoRA Fine-tuning
- **Authors**: Chang Liu, Jinqian Chen, Xiangyang Yang, Jihua Zhu
- **arXiv**: [2612.01189](http://arxiv.org/abs/2612.01189v1)
- **Published**: 2026-12-01
- **Categories**: cs.LG

> Low-rank adaptation (LoRA) enables communication-efficient federated fine-tuning of large language models, but standard FedLoRA averages the factors $A$ and $B$ separately even though the model update is determined by their product $ΔW=sBA$. Under task heterogeneity, directions that are locally usef...

### AUTOEMBED: Can Coding Agents Train Text Embedding Models?
- **Authors**: Adnan El Assadi, Isaac Chung, Deep Shah
- **arXiv**: [2612.01133](http://arxiv.org/abs/2612.01133v1)
- **Published**: 2026-12-01
- **Categories**: cs.AI

> Can coding agents autonomously train useful text embedding models? We introduce \textsc{AutoEmbed}, a configurable framework and benchmark for developing and evaluating embedding models under fixed budgets. Each run provides a base model, one H100, and ten hours. We split every evaluation task in ha...

### Fine-Tuning GridSFM Efficiently: Low-Rank Adaptation of Neural Surrogates for AC Optimal Power Flow
- **Authors**: Ninad Sonawane, Abhey Kalia, Shireen Kudukkil Manchingal
- **arXiv**: [2612.01088](http://arxiv.org/abs/2612.01088v1)
- **Published**: 2026-12-01
- **Categories**: cs.LG

> Grid foundation models offer reusable representations for power-system optimization, but deploying them across diverse networks requires affordable adaptation. Full fine-tuning updates the entire model for each specialization, creating a barrier to maintaining models for many grids. We investigate l...

### The Slippery Slope: Dose-Controlled Measurement of Reward-Gaming Behavior in a Small Language Model
- **Authors**: Wei Alexander Xin, Vikas Chelur, Rithika Devarakonda
- **arXiv**: [2612.00967](http://arxiv.org/abs/2612.00967v1)
- **Published**: 2026-12-01
- **Categories**: cs.AI, cs.CL, cs.LG

> How does the dose of corruption fine-tuning affect how often a language model misreports a fact supplied in its prompt? How does that dose affect what an activation probe can measure afterward? We study Gemma 2 2B IT as the dealer in a three-cup shell game. The dealer sees the location of the ball a...

### How Scoring Choices Affect Model Comparisons in Cross-Lingual Legal Document Classification
- **Authors**: Yunsong Hong, Yiheng Yang, Pinyi Li
- **arXiv**: [2612.00615](http://arxiv.org/abs/2612.00615v1)
- **Published**: 2026-12-01
- **Categories**: cs.CL

> Cross-lingual topic assignment allows a document service trained in one language to index texts written in another. We test how scoring rules affect model comparisons on matched English, German, and Polish versions of 600 European Union laws. For each of two backbones, we compare two low-rank adapta...

### Recovering LoRA Adapter Weights from Log-Probabilities
- **Authors**: Xujun Che, Xi Niu, Haopeng Zhang, Depeng Xu
- **arXiv**: [2612.00549](http://arxiv.org/abs/2612.00549v1)
- **Published**: 2026-11-30
- **Categories**: cs.LG, cs.CL, cs.CR

> Fine-tuning a public base model with a low-rank adapter is the standard way to build a deployed language model, and the adapter is then the only proprietary part of the deployment. We show that it can be recovered at the parameter level, not merely imitated, from the next-token log-probabilities a s...

### MELT: Multimodal Efficient Layer Trimming without Labels
- **Authors**: Alireza Parsay, Parsa Madinei, Miguel Eckstein, Ramtin Pedarsani
- **arXiv**: [2612.00402](http://arxiv.org/abs/2612.00402v1)
- **Published**: 2026-11-30
- **Categories**: cs.CV

> Multimodal models keep improving, largely by growing in size. This growth puts them out of reach wherever a model has to run on local hardware, as it often must in medicine for reasons of privacy. We present MELT, a method that trims the decoder of a large multimodal model without ground-truth respo...

### Shrink by the Tail, Cap by the Mean: Per-Crop Dosing for Few-Shot Denoiser Adaptation
- **Authors**: Mohammed Wattad, Tamir Shor, Alexander M. Bronstein
- **arXiv**: [2611.41823](http://arxiv.org/abs/2611.41823v1)
- **Published**: 2026-11-30
- **Categories**: cs.AI

> Adapting a pretrained denoiser to a new camera from four labeled pairs raises its mean PSNR but leaves many crops worse, and no label at deployment reveals which. Common controllers scale every correction by one shared amount, leaving harmed crops unprotected. We give each crop its own dose c, the f...

### FLAME: Federated Laplace-Aligned Mixture of Experts for Personalized LLM Fine-Tuning
- **Authors**: Haotian Xiang, Heng Zhang, Ping Xu, Qin Lu
- **arXiv**: [2611.41732](http://arxiv.org/abs/2611.41732v1)
- **Published**: 2026-11-30
- **Categories**: cs.LG, cs.AI

> Personalized federated fine-tuning of large language models calls for adaptation to heterogeneous client tasks together with reliable uncertainty estimates under limited local data. Existing personalized federated low-rank adaptation (LoRA) methods expose only a single level of cross-client locality...

### Generative Models are Generalist Multi-Task Dense Predictors
- **Authors**: Yangyang Xu, Yingjie Wang, Xi Ye, Jun Zhu
- **arXiv**: [2611.41576](http://arxiv.org/abs/2611.41576v1)
- **Published**: 2026-11-30
- **Categories**: cs.CV

> Transferring pretrained video generators to dense perception involves a central design choice: how to expose their learned representations to multi-task dense predictions. A common approach is to share not only the generative backbone but also its synthesis output space, casting semantic segmentatio...

### LiT: Towards Efficient Training for Continual Learning Intelligence
- **Authors**: Jingdi Lei, Di Zhang, Zhanqiu Zhang, Yiwen Guo, Soujanya Poria
- **arXiv**: [2611.41224](http://arxiv.org/abs/2611.41224v1)
- **Published**: 2026-11-30
- **Categories**: cs.LG, cs.AI, cs.CL

> As large language models increasingly serve as personal agents, they must adapt to diverse user needs and evolving environments. Continual learning seeks to enable this adaptation by allowing models to progressively acquire new knowledge and capabilities while retaining what they have previously lea...

### An Adaptive Physics-Guided Framework for Lithium-Ion Battery Temperature Forecasting
- **Authors**: Khoa Tran, Phone Wai Yan Moe, Tri Le
- **arXiv**: [2611.41213](http://arxiv.org/abs/2611.41213v1)
- **Published**: 2026-11-30
- **Categories**: cs.AI, cs.LG

> Accurate forecasting of lithium-ion battery temperature is essential for proactive thermal management and safe battery operation. However, existing approaches may inadequately capture historical operating information, inter-variable dependencies, and variations across battery cells. This study propo...

### Anatomically Normalized Macular OCT Thickness Maps for Neurodegenerative Disease Classification: A Model Benchmark
- **Authors**: Iker Moran-Cavero, Monica Hernandez, Elvira Mayordomo, Naiara Artiaga, Beatriz Cordon, Elena Garcia-Martin
- **arXiv**: [2611.40892](http://arxiv.org/abs/2611.40892v1)
- **Published**: 2026-11-30
- **Categories**: cs.CV, cs.AI

> Retinal optical coherence tomography (OCT) offers a non-invasive window into the central nervous system providing high-resolution cross-sectional images of the retina close to the optic nerve. In this study, we propose a comprehensive benchmark evaluating 2D high-resolution en-face macular thickness...

### Closing the Loop with Fixed-Point Self-Attention
- **Authors**: Mrinal Mathur, Barak A. Pearlmutter, Sergey Plis
- **arXiv**: [2611.40535](http://arxiv.org/abs/2611.40535v1)
- **Published**: 2026-11-30
- **Categories**: cs.LG, cs.AI

> In a standard transformer, each layer computes attention once: queries examine keys, select values, and move on. Fixed-Point Self-Attention (FPSA) revisits that computation by iterating the attention state within a layer until it approximately stabilizes. Values $V$ are derived from the layer input ...

### Enhancing sLLM Translation for the Construction Domain via Fine-tuning and Retrieval-Augmented Generation
- **Authors**: Min-Young Yu, Hanul Kim
- **arXiv**: [2611.40458](http://arxiv.org/abs/2611.40458v1)
- **Published**: 2026-11-30
- **Categories**: cs.CL, cs.LG

> Communication barriers between site managers and a growing foreign workforce are a serious safety risk on construction sites. General-purpose translation applications misread construction-specific terminology, including Japanese-derived site slang, and such errors can become a latent cause of seriou...

### PIF-3D: Segmentation-Free Point-Image Fusion for Fine-Grained Text-to-3D Retrieval
- **Authors**: Sankalp Sinha, Didier Stricker, Muhammad Zeshan Afzal
- **arXiv**: [2611.40437](http://arxiv.org/abs/2611.40437v1)
- **Published**: 2026-11-30
- **Categories**: cs.CV

> Fine-grained text-to-3D retrieval depends on cues distributed across geometry and appearance. Point clouds preserve three-dimensional structure, while rendered views expose complementary visual evidence and strong vision-language priors. Yet independently pooling these modalities prevents them from ...

### BiArbiter: Anchored One-Pass Bidirectional Multimodal Scoring for Unified Routing, Verification, and Decision-Making
- **Authors**: Haoyue Peng, Yuan Liu, Fanliang Hu, Lei Huang, Wenli Cai
- **arXiv**: [2611.40421](http://arxiv.org/abs/2611.40421v1)
- **Published**: 2026-11-30
- **Categories**: cs.AI

> Knowledge-based pipelines rely on four coupled decision primitives--checker routing, candidate ranking, trajectory verification, and multimodal choice. Current systems either deploy fragmented specialists or invoke generative chain-of-thought judges with multi-second latency and poor score calibrati...

---

## Suggested papers.json entries (DRAFT — review before merging)

```json
[
  {
    "id": "benigmim-2026",
    "title": "Where Did the Stability-Plasticity Dilemma Go? Rethinking Continual CLIP Benchmarks",
    "authors": [
      "Yasser Benigmim",
      "Imad Eddine Marouf",
      "Stéphane Lathuilière",
      "Karteek Alahari"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.07648",
    "paper_url": "https://arxiv.org/abs/2612.07648",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "chen-2026",
    "title": "MOST: Model Merging via Orthogonal Space Transformation",
    "authors": [
      "Hongbo Chen",
      "Zhekai Du",
      "Zhifei Liao",
      "Fengling Li",
      "Jingjing Li"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.07596",
    "paper_url": "https://arxiv.org/abs/2612.07596",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "zindari-2026",
    "title": "Theory of Adaptation and Retention",
    "authors": [
      "Ali Zindari",
      "Rotem Mulayoff",
      "Bruno Loureiro",
      "Sebastian U. Stich"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.07568",
    "paper_url": "https://arxiv.org/abs/2612.07568",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "karaboghossian-2026",
    "title": "Embedding Metagenomes via Parameter-Efficient Fine-Tuning",
    "authors": [
      "Theo Karaboghossian",
      "Yann Chevaleyre",
      "Kaiyuan Gong",
      "Jean-Daniel Zucker"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.07352",
    "paper_url": "https://arxiv.org/abs/2612.07352",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "schr-der-2026",
    "title": "Calibrated Closed-Form Direct Knowledge Editing in Language Models",
    "authors": [
      "Martin Schröder"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.06650",
    "paper_url": "https://arxiv.org/abs/2612.06650",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "shou-2026",
    "title": "High-Probability Generalization Analysis of LoRA Training by SGD",
    "authors": [
      "Cheng Shou",
      "Yunwen Lei"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.06649",
    "paper_url": "https://arxiv.org/abs/2612.06649",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "hindsbo-2026",
    "title": "Low-Cost Post-Training for Faster Pointing in Generalist VLMs",
    "authors": [
      "Nikolaj Hindsbo",
      "Tony Lei",
      "Sina Ehsani",
      "Bhanu Pallakonda",
      "Dakshi Goel",
      "Prag Mishra"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.06627",
    "paper_url": "https://arxiv.org/abs/2612.06627",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "bai-2026",
    "title": "S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models",
    "authors": [
      "Jiahang Bai",
      "Leyang Wang",
      "Zixuan Huang",
      "Wenxuan Guo",
      "Xutao Sun",
      "Kaixi Ying",
      "Xiaowen Qin",
      "Ze Chen",
      "Erjin Zhou",
      "Yixing Gao"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.06133",
    "paper_url": "https://arxiv.org/abs/2612.06133",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "chatzipantazis-2026",
    "title": "Point Clustering Encoders",
    "authors": [
      "Evangelos Chatzipantazis",
      "Guillem Brasó",
      "Cristiano Saltori",
      "Sérgio Agostinho",
      "Kostas Daniilidis",
      "Aljoša Ošep",
      "Laura Leal-Taixé"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.06017",
    "paper_url": "https://arxiv.org/abs/2612.06017",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "kang-2026",
    "title": "Frozen Task Modules as Router Views for Rehearsal-Free Class-Incremental Learning",
    "authors": [
      "Haeyong Kang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.05306",
    "paper_url": "https://arxiv.org/abs/2612.05306",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "spiegelhalter-2026",
    "title": "When Does Fine-Tuning Overtake Prompting? An Accuracy and Cost Analysis of Small Language Models on Narrow Tasks",
    "authors": [
      "Urs Spiegelhalter",
      "Jörg K. H. Franke",
      "Frank Hutter"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.05231",
    "paper_url": "https://arxiv.org/abs/2612.05231",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "lin-2026",
    "title": "CORE: Counterfactual Robust Expert Learning for Backdoor-Resilient Continual Learning",
    "authors": [
      "Keyu Lin",
      "Qihe Liu",
      "Fei Ye",
      "Shijie Zhou",
      "JiGuo Yu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.05185",
    "paper_url": "https://arxiv.org/abs/2612.05185",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "gopisetty-2026",
    "title": "Placement Matters: Retention-Aware Frequency-Support Windows for Fourier-Domain Parameter-Efficient Fine-Tuning",
    "authors": [
      "Likhith Gopisetty"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.05180",
    "paper_url": "https://arxiv.org/abs/2612.05180",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "zheng-2026",
    "title": "Exploiting Symmetry in Low-Rank Decomposition for LoRA Fusion",
    "authors": [
      "Zaiyi Zheng",
      "Binchi Zhang",
      "Liang Wu",
      "Jundong Li"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.05001",
    "paper_url": "https://arxiv.org/abs/2612.05001",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "li-2026",
    "title": "EWC-IA3: Adapter Geometry Determines Forgetting in Continual Parameter-Efficient Fine-Tuning",
    "authors": [
      "Xiaoyan Li",
      "Lanpei Li",
      "Massimo Coppola",
      "Vincenzo Lomonaco",
      "Antonio Carta"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.04849",
    "paper_url": "https://arxiv.org/abs/2612.04849",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "shan-2026",
    "title": "AdaVGGT: Self-Supervised Test-Time Adaptation of VGGT",
    "authors": [
      "Yao Shan",
      "Xingyu Chen",
      "Yuliang Xiu",
      "Naiyan Wang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.03732",
    "paper_url": "https://arxiv.org/abs/2612.03732",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "mandal-2026",
    "title": "Fine-Tuning Large Models on Smaller GPUs: Does Streaming the Model One Layer at a Time (Layer-Streamed QLoRA) Match Standard QLoRA?",
    "authors": [
      "Ashwini Mandal",
      "Kashish Bataju",
      "Projan Shakya",
      "Supriya Adhikari",
      "Shreya Shrestha",
      "Kristina Ghimire",
      "Vaghawan Ojha"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.03585",
    "paper_url": "https://arxiv.org/abs/2612.03585",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "li-2026",
    "title": "Radio2Map: Reading 3D Cities from Sparse Radio Measurements with an Image Editor",
    "authors": [
      "Xin Li",
      "Yiyang Zhu",
      "Chau Yuen"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.03464",
    "paper_url": "https://arxiv.org/abs/2612.03464",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "an-2026",
    "title": "PRESS-AD: PCA Residuals for Encoder Supervision and Scoring in Few-Shot Industrial Anomaly Detection",
    "authors": [
      "Bang An",
      "Yuhang Liu",
      "Bingyang Guo",
      "Jianing Duan",
      "Haoyuan Li",
      "Ruiyun Yu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.03160",
    "paper_url": "https://arxiv.org/abs/2612.03160",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "jin-2026",
    "title": "What Predicts Forgetting in LoRA Fine-Tuning Across Optimizers",
    "authors": [
      "Zhiyong Jin"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.02912",
    "paper_url": "https://arxiv.org/abs/2612.02912",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "yu-2026",
    "title": "QUOTE: Query-Anchored Unbalanced Optimal Transport for Efficient Video Temporal Grounding",
    "authors": [
      "An Yu",
      "Ting Yu Tsai",
      "Yu-Fan Lin",
      "Zhenfei Zhang",
      "Felix X. -F. Ye",
      "Xin Li",
      "Ming-Ching Chang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.02686",
    "paper_url": "https://arxiv.org/abs/2612.02686",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "chen-2026",
    "title": "Beyond Reweighting: Architectural Post-Training for Reasoning LLMs",
    "authors": [
      "BoHao Chen"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.02014",
    "paper_url": "https://arxiv.org/abs/2612.02014",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "rossi-2026",
    "title": "Benchmarking Membership Privacy Risks in Preference-Based LLM Post-Training",
    "authors": [
      "Lorenzo Rossi",
      "Kaif Shaikh",
      "Franziska Boenisch",
      "Adam Dziedzic"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.02551",
    "paper_url": "https://arxiv.org/abs/2612.02551",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "wang-2026",
    "title": "SF-DST: Adapting Vision-Language Models for Anomaly Detection via Asymmetric Modulation and A-LoRA",
    "authors": [
      "Zhipeng Wang",
      "Xiaofei Li",
      "Dong Zhao",
      "Yonghong Song"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.01552",
    "paper_url": "https://arxiv.org/abs/2612.01552",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "abdullah-2026",
    "title": "DualSight: Learning to Disentangle Artifact and Semantic Features for Detection of Diffusion-Generated Images",
    "authors": [
      "Ahmed Abdullah",
      "Nikolas Ebert",
      "Oliver Wasenmüller"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.01533",
    "paper_url": "https://arxiv.org/abs/2612.01533",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "kong-2026",
    "title": "CoG-Bio:Adapting Vision Foundation Models for Structured Ultrasound Biometry",
    "authors": [
      "Minghao Kong",
      "Rui Zeng",
      "Zirong Liu",
      "Zinan Xiong",
      "Haofei Wang",
      "Jianxin Wu",
      "Jieyun Bai",
      "Rongjie Wang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.01347",
    "paper_url": "https://arxiv.org/abs/2612.01347",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "liu-2026",
    "title": "FedReCall: Recalling Client-Specific Directions in Federated LoRA Fine-tuning",
    "authors": [
      "Chang Liu",
      "Jinqian Chen",
      "Xiangyang Yang",
      "Jihua Zhu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.01189",
    "paper_url": "https://arxiv.org/abs/2612.01189",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "assadi-2026",
    "title": "AUTOEMBED: Can Coding Agents Train Text Embedding Models?",
    "authors": [
      "Adnan El Assadi",
      "Isaac Chung",
      "Deep Shah"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.01133",
    "paper_url": "https://arxiv.org/abs/2612.01133",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "sonawane-2026",
    "title": "Fine-Tuning GridSFM Efficiently: Low-Rank Adaptation of Neural Surrogates for AC Optimal Power Flow",
    "authors": [
      "Ninad Sonawane",
      "Abhey Kalia",
      "Shireen Kudukkil Manchingal"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.01088",
    "paper_url": "https://arxiv.org/abs/2612.01088",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "xin-2026",
    "title": "The Slippery Slope: Dose-Controlled Measurement of Reward-Gaming Behavior in a Small Language Model",
    "authors": [
      "Wei Alexander Xin",
      "Vikas Chelur",
      "Rithika Devarakonda"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.00967",
    "paper_url": "https://arxiv.org/abs/2612.00967",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "hong-2026",
    "title": "How Scoring Choices Affect Model Comparisons in Cross-Lingual Legal Document Classification",
    "authors": [
      "Yunsong Hong",
      "Yiheng Yang",
      "Pinyi Li"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.00615",
    "paper_url": "https://arxiv.org/abs/2612.00615",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "che-2026",
    "title": "Recovering LoRA Adapter Weights from Log-Probabilities",
    "authors": [
      "Xujun Che",
      "Xi Niu",
      "Haopeng Zhang",
      "Depeng Xu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.00549",
    "paper_url": "https://arxiv.org/abs/2612.00549",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "parsay-2026",
    "title": "MELT: Multimodal Efficient Layer Trimming without Labels",
    "authors": [
      "Alireza Parsay",
      "Parsa Madinei",
      "Miguel Eckstein",
      "Ramtin Pedarsani"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.00402",
    "paper_url": "https://arxiv.org/abs/2612.00402",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "wattad-2026",
    "title": "Shrink by the Tail, Cap by the Mean: Per-Crop Dosing for Few-Shot Denoiser Adaptation",
    "authors": [
      "Mohammed Wattad",
      "Tamir Shor",
      "Alexander M. Bronstein"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.41823",
    "paper_url": "https://arxiv.org/abs/2611.41823",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "xiang-2026",
    "title": "FLAME: Federated Laplace-Aligned Mixture of Experts for Personalized LLM Fine-Tuning",
    "authors": [
      "Haotian Xiang",
      "Heng Zhang",
      "Ping Xu",
      "Qin Lu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.41732",
    "paper_url": "https://arxiv.org/abs/2611.41732",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "xu-2026",
    "title": "Generative Models are Generalist Multi-Task Dense Predictors",
    "authors": [
      "Yangyang Xu",
      "Yingjie Wang",
      "Xi Ye",
      "Jun Zhu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.41576",
    "paper_url": "https://arxiv.org/abs/2611.41576",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "lei-2026",
    "title": "LiT: Towards Efficient Training for Continual Learning Intelligence",
    "authors": [
      "Jingdi Lei",
      "Di Zhang",
      "Zhanqiu Zhang",
      "Yiwen Guo",
      "Soujanya Poria"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.41224",
    "paper_url": "https://arxiv.org/abs/2611.41224",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "tran-2026",
    "title": "An Adaptive Physics-Guided Framework for Lithium-Ion Battery Temperature Forecasting",
    "authors": [
      "Khoa Tran",
      "Phone Wai Yan Moe",
      "Tri Le"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.41213",
    "paper_url": "https://arxiv.org/abs/2611.41213",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "moran-cavero-2026",
    "title": "Anatomically Normalized Macular OCT Thickness Maps for Neurodegenerative Disease Classification: A Model Benchmark",
    "authors": [
      "Iker Moran-Cavero",
      "Monica Hernandez",
      "Elvira Mayordomo",
      "Naiara Artiaga",
      "Beatriz Cordon",
      "Elena Garcia-Martin"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.40892",
    "paper_url": "https://arxiv.org/abs/2611.40892",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "mathur-2026",
    "title": "Closing the Loop with Fixed-Point Self-Attention",
    "authors": [
      "Mrinal Mathur",
      "Barak A. Pearlmutter",
      "Sergey Plis"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.40535",
    "paper_url": "https://arxiv.org/abs/2611.40535",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "yu-2026",
    "title": "Enhancing sLLM Translation for the Construction Domain via Fine-tuning and Retrieval-Augmented Generation",
    "authors": [
      "Min-Young Yu",
      "Hanul Kim"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.40458",
    "paper_url": "https://arxiv.org/abs/2611.40458",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "sinha-2026",
    "title": "PIF-3D: Segmentation-Free Point-Image Fusion for Fine-Grained Text-to-3D Retrieval",
    "authors": [
      "Sankalp Sinha",
      "Didier Stricker",
      "Muhammad Zeshan Afzal"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.40437",
    "paper_url": "https://arxiv.org/abs/2611.40437",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  },
  {
    "id": "peng-2026",
    "title": "BiArbiter: Anchored One-Pass Bidirectional Multimodal Scoring for Unified Routing, Verification, and Decision-Making",
    "authors": [
      "Haoyue Peng",
      "Yuan Liu",
      "Fanliang Hu",
      "Lei Huang",
      "Wenli Cai"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.40421",
    "paper_url": "https://arxiv.org/abs/2611.40421",
    "code_url": null,
    "category": [
      "other"
    ],
    "domain": [
      "nlp"
    ],
    "backbone": [],
    "key_idea": "TODO: one-sentence summary",
    "trainable_params_ratio": "",
    "open_source": "none",
    "tags": [
      "new"
    ],
    "added_date": "2026-12-07"
  }
]
```
