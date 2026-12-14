# New arXiv PEFT papers — 2026-12-14

_Window: last 7 days. Queries:_
- `parameter-efficient fine-tuning`
- `LoRA fine-tuning`
- `adapter tuning`
- `prompt tuning large language model`
- `low-rank adaptation`

Total new (deduped against papers.json): **36**.

## Candidates

### FluxLoRA: Flux-Limited Dynamical Low-Rank Adaptation under Noisy Pseudo-Labels
- **Authors**: Hongyang He, Xinyuan Song, Daizong Liu, Victor Sanchez
- **arXiv**: [2612.18687](http://arxiv.org/abs/2612.18687v1)
- **Published**: 2026-12-11
- **Categories**: cs.CV, cs.AI

> Pseudo-label errors can affect both the values and the subspaces of low-rank updates of vision foundation models in semi-supervised learning. To alleviate this, we propose FluxLoRA, which treats per-sample gradients as a matrix-valued field in the compact adaptation core. A feature graph and labeled...

### Config2Weights: Generating LLM Initializations from Architecture Configurations
- **Authors**: Bedionita Soro, Aoxuan Silvia Zhang, Bruno Andreis, Boris Knyazev, Song Chong, Sung Ju Hwang
- **arXiv**: [2612.18451](http://arxiv.org/abs/2612.18451v1)
- **Published**: 2026-12-11
- **Categories**: cs.LG

> Training large language models (LLMs) from scratch remains prohibitively expensive, motivating growing interest in weight-space generative modeling as a route to direct parameter synthesis. Existing generative approaches, however, are largely confined to small vision models or model-specific, task-c...

### LoRA Rank Allocation from a Searched Mixture of Three Layer Signals Gives No Gain over Uniform Rank: A Controlled Study
- **Authors**: Hironmoy Roy Rudra, Priyankan Biswas, Zamiul Rashid, Sabbir Hossain Prince, Md Musfikur Rahman Sifar, Farig Sadeque
- **arXiv**: [2612.18087](http://arxiv.org/abs/2612.18087v1)
- **Published**: 2026-12-11
- **Categories**: cs.LG

> Low-rank adaptation (LoRA) gives every adapted layer the same rank. Several methods instead distribute a rank budget by an estimate of layer importance. We introduce and test one such design, task-specific dynamic LoRA (TSDLoRA). It scores each layer before fine-tuning by attention entropy, a gradie...

### ECS: Error-Clustered Steering for Post-Training Correction of Language Models
- **Authors**: Na Li, Kaiyang Hu, Dunlu Peng
- **arXiv**: [2612.17915](http://arxiv.org/abs/2612.17915v1)
- **Published**: 2026-12-11
- **Categories**: cs.CL, cs.AI

> Parameter-efficient fine-tuning (PEFT) adapts language models to downstream tasks at low cost, yet PEFT-adapted models can still retain systematic residual errors. Existing activation-steering methods often rely on a single global direction, which can obscure heterogeneous error patterns and limit c...

### COLORS: Continual Learning with Consolidated Orthogonal LoRA Subspaces
- **Authors**: Debabrata Mandal, Zhihan Peng, Praneeth Chakravarthula
- **arXiv**: [2612.17876](http://arxiv.org/abs/2612.17876v1)
- **Published**: 2026-12-11
- **Categories**: cs.CV

> We introduce Consolidated Orthogonal LoRA Subspaces (COLORS), a continual learning framework that enables foundational models to learn an expanding set of tasks while consolidating shared skills, with minimal parameter growth and without forgetting previously learned tasks. COLORS makes no assumptio...

### ET$^5$: Efficient Initialization for Linearizing Vision Transformers with Test-Time Training
- **Authors**: Guangfu Guo, Xiaoqian Lu, Linsey Pang, Weiran Yao, Haolin Chen, Long Cheng, Kunpeng Liu
- **arXiv**: [2612.17844](http://arxiv.org/abs/2612.17844v1)
- **Published**: 2026-12-11
- **Categories**: cs.CV, cs.LG

> Converting pretrained Vision Transformers to Test-Time Training (TTT) models allows the pretrained weights to be reused, but the randomly initialized TTT parameters require substantial fine-tuning. The initialization of a TTT layer determines how its inner model adapts to each input sequence, and we...

### Planeswalkers: Grassmannian Learning for Parameter-Efficient Fine-Tuning
- **Authors**: Pawel Olszowiec, Michal Byra, Grzegorz Gruszczynski, Maciej Zelaszczyk, Michal P. Karpowicz, Neo Christopher Chung
- **arXiv**: [2612.17813](http://arxiv.org/abs/2612.17813v1)
- **Published**: 2026-12-11
- **Categories**: cs.AI

> Each task occupies its own region of weight space. A low-rank adapter searches for that region within a subspace of updates. A subspace fixed before training or a frozen output side can miss the region, while a freely learned output subspace (LoRA-FA) costs $nr$ numbers per layer. We formalize the q...

### READ: Evidence-Grounded Memorization Mitigation in Vision-Language Models
- **Authors**: Zequn Chen, Jingfen Zhang, Siyuan Huang, Hongcheng Wang
- **arXiv**: [2612.17785](http://arxiv.org/abs/2612.17785v1)
- **Published**: 2026-12-10
- **Categories**: cs.CV, cs.AI

> Fine-tuning vision-language models (VLMs) with low-rank adaptation (LoRA) can reinforce memorized training associations, causing predictions to rely on previously observed training content rather than current visual evidence. Repeated training images of the same identity, captured from different ang...

### Transformer-in-Paper and The Next Word Lab: An open hands-on resource for language-model literacy
- **Authors**: Vijayaraj Nagarajan, Yingyos Jittayasothorn, Rachel R. Caspi
- **arXiv**: [2612.17593](http://arxiv.org/abs/2612.17593v1)
- **Published**: 2026-12-10
- **Categories**: cs.CL, cs.CY, cs.HC

> Language-model interfaces reveal little about how text predictions are computed or how training differs from inference. We developed Transformer-in-Paper and The Next Word Lab, an open-source educational resource connecting manual arithmetic to model training, domain adaptation, and the distinction ...

### Learning Without Looking Back: Spherical Prototype Routing and Chebyshev Adaptation for Domain-Incremental Learning
- **Authors**: Soham Lahiri, Bikash Santra
- **arXiv**: [2612.17312](http://arxiv.org/abs/2612.17312v1)
- **Published**: 2026-12-10
- **Categories**: cs.CV, cs.AI, cs.LG

> Domain-incremental learning (DIL) requires adapting to sequential domains without catastrophic forgetting or access to domain identities at inference. We propose ScePA, a rehearsal-free framework that integrates spherical prototype-based domain routing with parameter-efficient continual adaptation. ...

### When Gradient Agreement Misleads: Cross-Domain Transfer for Parameter-Efficient Adaptation of Grounding DINO
- **Authors**: Iliya Jafarizadeh, Amir Mahdi Sajjadi, Sayeh Mirzaei
- **arXiv**: [2612.16824](http://arxiv.org/abs/2612.16824v1)
- **Published**: 2026-12-10
- **Categories**: cs.AI, cs.CV

> A score can rank matrices well within one module and still misallocate a shared adapter budget across modules. We examine this distinction in Grounding DINO-T using 36 frozen-gradient probes across eight domains and 60 low-rank adaptation (LoRA) runs across four targets. Target Agreement (T-Agree) p...

### Implicit Orthogonal Routing in LoRA Merging
- **Authors**: Gal Aharoni, Lior Wolf
- **arXiv**: [2612.16644](http://arxiv.org/abs/2612.16644v1)
- **Published**: 2026-12-10
- **Categories**: cs.LG, cs.CL

> Low-Rank Adaptation (LoRA) makes it cheap to fine-tune a language model for many separate tasks, but serving all those adapters requires storing every adapter and routing each request. Merging them into one static LoRA removes this overhead, yet existing mergers lose accuracy as more tasks are added...

### CS-LoRA: Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation
- **Authors**: Jinglun Yu, Yihao Ouyang, Yichen Li, Zixuan Yuan, Zihao Wu, Yuanquan Wang
- **arXiv**: [2612.16596](http://arxiv.org/abs/2612.16596v1)
- **Published**: 2026-12-10
- **Categories**: cs.AI

> Low-rank adaptation (LoRA) is widely used for parameter-efficient fine-tuning of foundation models. Existing variants primarily improve efficiency through factor freezing, parameter sharing, or rank-level allocation, yet still rely on dense, unstructured input projections and output mappings. We obs...

### Towards Robust Continual Learning with Semantic-Gradient Coherence
- **Authors**: Zijie Zhou, Wanxing Zhu, Wangshu Ma, Qihe Liu, Shijie Zhou, Jiguo Yu, Fei Ye
- **arXiv**: [2612.16430](http://arxiv.org/abs/2612.16430v1)
- **Published**: 2026-12-10
- **Categories**: cs.CV

> Continual learning methods typically assume clean training streams, an assumption that breaks down in open-world deployments where adversaries can inject poisoned samples into sequentially arriving tasks and such a setting is called Continual Learning under Data Poisoning (CLDP). This forces the mod...

### Do Motion Representations Actually Capture Motion?
- **Authors**: Rajeev Goel, Utkarsh Nath, Utkrisht Nath, Shrinu Kushagra, Pavan K. Turaga, Tejaswi Gowda
- **arXiv**: [2612.16199](http://arxiv.org/abs/2612.16199v1)
- **Published**: 2026-12-10
- **Categories**: cs.CV

> Motion transfer extracts a subject's movement from a source video and applies it to a new subject in a different scene. However, raw video captures apparent motion, superimposing subject kinematics onto camera ego-motion and scene geometry. Existing methods derive driving signals directly from this ...

### Can we intervene in a Deep Learning Weather Prediction Model? --- Opportunities and Perspectives
- **Authors**: Philine L. Bommer, Marlene Kretschmer, Anna Hedström, Emma Kasteleyn, Ana Lucic, Fiona R. Spuler, Fanny Lehmann, Marina Marie-Claire Höhne
- **arXiv**: [2612.16160](http://arxiv.org/abs/2612.16160v1)
- **Published**: 2026-12-10
- **Categories**: cs.LG

> Deep learning weather prediction (DLWP) models achieve competitive global skill compared to numerical weather prediction, yet their opacity limits verification of underlying physical dynamics. Explainable AI techniques, such as Integrated Gradients, approximate input-output sensitivities or partial ...

### MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design
- **Authors**: Yongjun He, Boran Han, Annan Yu, Yu Huang, Xiyuan Zhang, Bernie Wang, Shuai Zhang
- **arXiv**: [2612.15467](http://arxiv.org/abs/2612.15467v1)
- **Published**: 2026-12-09
- **Categories**: cs.LG, cs.DC

> Recurrent computation in latent space has emerged as an efficient and promising paradigm for solving complex and logic-intensive tasks. Recent looped architectures realize this paradigm by recurrently applying the same stack of Transformer layers before generating each token, decoupling the amount o...

### Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups
- **Authors**: Di Zhu, Zihan Chen, Lei Nico Zheng
- **arXiv**: [2612.15369](http://arxiv.org/abs/2612.15369v1)
- **Published**: 2026-12-09
- **Categories**: cs.CL, cs.AI, cs.LG, cs.MA

> Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is trained on its own verified discussions, generation after generation, and its accuracy on tasks with distributed information rises without answer label...

### Rank Directions Matter: Retaining, Reallocating, and Reactivating LoRA Directions for Continual Learning
- **Authors**: Hao Yu, Quan Cheng, Lijun Zhang
- **arXiv**: [2612.15207](http://arxiv.org/abs/2612.15207v1)
- **Published**: 2026-12-09
- **Categories**: cs.LG, cs.CV

> Continual learning (CL) requires models to learn from sequential tasks while preserving knowledge acquired from earlier tasks. Low-rank adaptation (LoRA) adapts foundation models parameter-efficiently, yet sequentially updating a shared adapter can overwrite earlier knowledge, whereas accumulating t...

### CoSTA: Conversation State-Aware Routing for Multi-Turn Assistants
- **Authors**: Bhavyaa Goyal, Kartik Basavaraj Angadi, Wiktor Sobanski, Sourav Verma, Hooman Sedghamiz, Knarig Arabshian, Sadegh Mohammadi
- **arXiv**: [2612.15189](http://arxiv.org/abs/2612.15189v2)
- **Published**: 2026-12-09
- **Categories**: cs.CL, cs.AI

> Language-model routing must match model capabilities to task demands that may be unclear from the latest user message in multi-turn conversations. We introduce CoSTA (Conversation State-aware Tier Assignment), which uses a fine-tuned open-weight router to select one of four ordered model tiers befor...

### Multi-LoRA Training: Synchronization Is All Devices Don't Need
- **Authors**: Nemo Lv, Rio Yang, Nolan Ho, Steven Chiang, Kieran Liu, Atlas Zeng, Bosong Yang, Andrew Chen, Pony Ma
- **arXiv**: [2612.15016](http://arxiv.org/abs/2612.15016v1)
- **Published**: 2026-12-09
- **Categories**: cs.LG, cs.AI, cs.DC

> Concurrent LoRA fine-tuning multiplexes independent tenant sessions over a shared model, yet existing multi-LoRA systems across GPUs stall on online workloads. Pipeline parallelism leaves bubbles from heavy vocabulary projection on the final stage and varying sequence lengths, while sharded data par...

### Lock the Start, Soften the Rest: Split-Position Knowledge Distillation for Input-Free Continual Learning
- **Authors**: Zhiyuan Gu, Qinglin Ye, Yu Fu, Shilong Xu, Xingyu Guo, Wenchao Du, Mingxue Liao
- **arXiv**: [2612.14931](http://arxiv.org/abs/2612.14931v1)
- **Published**: 2026-12-09
- **Categories**: cs.LG, cs.AI

> Can a frozen teacher preserve earlier tasks when it sees their answers without their original inputs? Under a strictly input-free protocol, we store only task prompts and compact output prototypes, requiring just 1.73 KiB for all stored intent labels. Applying uniform distillation across every outpu...

### LoST: Localized Sparse Fine-Tuning for Large-Scale Pre-Trained Models
- **Authors**: Zijun Xiong, Xianchao Guan, Zheng Zhang
- **arXiv**: [2612.14563](http://arxiv.org/abs/2612.14563v1)
- **Published**: 2026-12-09
- **Categories**: cs.LG

> Parameter-efficient fine-tuning (PEFT) provides a practical alternative to full fine-tuning (FFT) for adapting large-scale pre-trained models, yet existing low-rank and sparse paradigms face fundamental structural limitations: low-rank methods constrain updates to a restricted subspace, while contem...

### A Systematic Study of Dysarthric Speech Recognition across Etiologies and Severity Levels
- **Authors**: Elias Naske, Ling Sun, Benjamin Glidden, Shuju Shi
- **arXiv**: [2612.13859](http://arxiv.org/abs/2612.13859v2)
- **Published**: 2026-12-08
- **Categories**: eess.AS, cs.CL, cs.LG

> Automatic speech recognition (ASR) has achieved remarkable accuracy on typical speech. However, performance degrades substantially for speakers with motor speech disorders. This performance gap directly limits the assistive and downstream applications where ASR is needed most. In this work, we prese...

### Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation
- **Authors**: Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser
- **arXiv**: [2612.13678](http://arxiv.org/abs/2612.13678v1)
- **Published**: 2026-12-08
- **Categories**: cs.CV, cs.AI, cs.GR

> Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3D proxies over time are hard to author and edit predictably when several objects move together. We a...

### Adaptive SLM-Based Guardrails via Hybrid Loss LoRA Fine-tuning for Adversarial Robustness
- **Authors**: Tran Sinh Phuong Pham
- **arXiv**: [2612.12682](http://arxiv.org/abs/2612.12682v1)
- **Published**: 2026-12-08
- **Categories**: cs.AI, cs.LG

> This work presents a lightweight adaptive guardrail framework that combines supervised contrastive learning with cross-entropy loss through a novel hybrid objective, enabling rapid adaptation to new threats while maintaining computational efficiency. The proposed approach leverages a small language ...

### From Generalization to Adaptation: Rolling-Origin Subject-Specific Continual Learning for EEG Foundation Models
- **Authors**: Baijia Yu, Kanglei Zhou, Dongyang Li, Liyuan Wang
- **arXiv**: [2612.12572](http://arxiv.org/abs/2612.12572v1)
- **Published**: 2026-12-08
- **Categories**: cs.LG

> Electroencephalography (EEG) foundation models have shown promising transferability across downstream decoding tasks, yet most studies focus on cross-subject generalization or static within-subject evaluation. In practice, EEG systems are often used repeatedly by the same individual, requiring susta...

### Variance-Restored Associative Right-Whitening for Continual Low-Rank Adaptation of Large Language Models
- **Authors**: YongShun Wang, Yong Ma
- **arXiv**: [2612.12461](http://arxiv.org/abs/2612.12461v1)
- **Published**: 2026-12-08
- **Categories**: cs.LG, cs.AI

> Rehearsal-free continual low-rank adaptation (LoRA) of large language models (LLMs) with static backbone merging must curb forgetting without eroding foundational skills such as mathematical reasoning. Parameter-space heuristics ignore historical input geometry, whereas dense input-covariance whiten...

### SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents
- **Authors**: Qiang Yu, Chuanyi Liu
- **arXiv**: [2612.12436](http://arxiv.org/abs/2612.12436v1)
- **Published**: 2026-12-08
- **Categories**: cs.CR, cs.AI, cs.CL, cs.LG

> Indirect prompt injection (IPI) embeds malicious instructions in tool responses and induces large language model (LLM) agents to issue unauthorized tool calls. Existing defenses either leave a high attack success rate (ASR) or block most attacks at the cost of a marked drop in task completion. We pr...

### SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi
- **Authors**: Mubashir Ali Jamali, Danish Mahdi
- **arXiv**: [2612.11651](http://arxiv.org/abs/2612.11651v1)
- **Published**: 2026-12-07
- **Categories**: cs.CL, cs.AI

> SindhiLLM adapts TinyLlama-1.1B to Sindhi through continued pretraining, or CPT, on text from 3.91 million rows and supervised fine-tuning, or SFT, on 155,136 instructions. Both used low-rank adaptation and a rebuilt 42,681-entry vocabulary. From pretrained TinyLlama to SFT, classifiers fitted to fr...

### Post-training LLMs could have parameter updates with power-law decayed spectra under Hadamard division
- **Authors**: Qiushi Huang, Yu Zhang, Yang Chen, Shuhao Chen, Haonan Hu, Yunhao Gou, Bo Wu, Tom Ko, Yuhua Qian, Lilian Tang, Qiang Yang
- **arXiv**: [2612.11315](http://arxiv.org/abs/2612.11315v1)
- **Published**: 2026-12-07
- **Categories**: cs.LG, cs.AI

> Large language models (LLMs) have demonstrated strong performance across diverse tasks. A typical training process of LLMs includes pre-training and post-training, where full fine-tuning parameters in pre-trained LLMs during post-training incurs substantial computational costs. To reduce the costs, ...

### From Raw Text to Universal Dependencies Revisited: Monolingual Versus Multilingual Models Using Parameter-Efficient Training
- **Authors**: Tiberiu Boros, Radu Chivereanu
- **arXiv**: [2612.10975](http://arxiv.org/abs/2612.10975v2)
- **Published**: 2026-12-07
- **Categories**: cs.CL, cs.LG

> This paper revisits raw text processing to Universal Dependencies (UD) by evaluating DeBERTa-v3-large combined with parameter-efficient fine-tuning (PEFT). We implement an end-to-end pipeline, featuring a custom tokenizer, POS tagger, lemmatizer, and a biaffine dependency parser-enhanced by adapter ...

### Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits
- **Authors**: Zhaoqun Sun, Ningyi Xie, Jinshan Zhang, Jiaqi Liu, Wending Zhao
- **arXiv**: [2612.10917](http://arxiv.org/abs/2612.10917v1)
- **Published**: 2026-12-07
- **Categories**: quant-ph, cs.LG

> Spectral parameter-efficient fine-tuning exploits the spectral structure of pretrained weights to guide task-specific updates, enabling more effective use of a limited trainable parameter budget. However, broader spectral coverage increases the parameter cost of joint dense transformations. We intro...

### Lightweight Structured Chain-of-Thought Learning for Low-Resource Taiwanese Hokkien ASR
- **Authors**: Wei-Jun Mao, Kuan-Tang Huang, Tien-Hong Lo, Yung-Chang Hsu, Berlin Chen
- **arXiv**: [2612.10578](http://arxiv.org/abs/2612.10578v1)
- **Published**: 2026-12-07
- **Categories**: cs.SD, cs.CL

> Recent speech language models have made it possible to formulate automatic speech recognition (ASR) as contextual generation, where auxiliary textual cues can guide transcription beyond direct mapping from speech to text. However, explicitly generating chain-of-thought (CoT) reasoning before transcr...

### PaCoLA: Guiding Low-Rank Adaptation with Paired-Prototype Completion for Visual Recognition with Missing Modalities
- **Authors**: Yuqi Ji, Junjie Ke, Kaifan Zhang, Jun Liu, Bo Han, Lihuo He, Yu Zheng, Jie Li, Sicheng Zhao
- **arXiv**: [2612.10402](http://arxiv.org/abs/2612.10402v2)
- **Published**: 2026-12-07
- **Categories**: cs.CV

> Pretrained vision-language models (VLMs) align images and text within a shared feature space to exploit complementary cues, yet their downstream recognition performance degrades under missing-modality conditions in real-world scenarios. Although existing methods encode cross-modal knowledge into sha...

### HERA: High Effective Rank Adaptation via Kronecker-Structured Bases for Parameter-Efficient Fine-Tuning
- **Authors**: Changya Li, Xiaotong Zhang, Haotian Gao, Feng Zhang, Hongjian Gan, Han Liu
- **arXiv**: [2612.10249](http://arxiv.org/abs/2612.10249v1)
- **Published**: 2026-12-07
- **Categories**: cs.LG, stat.ML

> Parameter-Efficient Fine-Tuning (PEFT) methods adapt large language models to downstream tasks by updating only a small number of parameters. Although LoRA is widely adopted for its simplicity and efficiency, its low-rank constraint may limit the expressive capacity of updates, particularly for comp...

---

## Suggested papers.json entries (DRAFT — review before merging)

```json
[
  {
    "id": "he-2026",
    "title": "FluxLoRA: Flux-Limited Dynamical Low-Rank Adaptation under Noisy Pseudo-Labels",
    "authors": [
      "Hongyang He",
      "Xinyuan Song",
      "Daizong Liu",
      "Victor Sanchez"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.18687",
    "paper_url": "https://arxiv.org/abs/2612.18687",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "soro-2026",
    "title": "Config2Weights: Generating LLM Initializations from Architecture Configurations",
    "authors": [
      "Bedionita Soro",
      "Aoxuan Silvia Zhang",
      "Bruno Andreis",
      "Boris Knyazev",
      "Song Chong",
      "Sung Ju Hwang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.18451",
    "paper_url": "https://arxiv.org/abs/2612.18451",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "rudra-2026",
    "title": "LoRA Rank Allocation from a Searched Mixture of Three Layer Signals Gives No Gain over Uniform Rank: A Controlled Study",
    "authors": [
      "Hironmoy Roy Rudra",
      "Priyankan Biswas",
      "Zamiul Rashid",
      "Sabbir Hossain Prince",
      "Md Musfikur Rahman Sifar",
      "Farig Sadeque"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.18087",
    "paper_url": "https://arxiv.org/abs/2612.18087",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "li-2026",
    "title": "ECS: Error-Clustered Steering for Post-Training Correction of Language Models",
    "authors": [
      "Na Li",
      "Kaiyang Hu",
      "Dunlu Peng"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.17915",
    "paper_url": "https://arxiv.org/abs/2612.17915",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "mandal-2026",
    "title": "COLORS: Continual Learning with Consolidated Orthogonal LoRA Subspaces",
    "authors": [
      "Debabrata Mandal",
      "Zhihan Peng",
      "Praneeth Chakravarthula"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.17876",
    "paper_url": "https://arxiv.org/abs/2612.17876",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "guo-2026",
    "title": "ET$^5$: Efficient Initialization for Linearizing Vision Transformers with Test-Time Training",
    "authors": [
      "Guangfu Guo",
      "Xiaoqian Lu",
      "Linsey Pang",
      "Weiran Yao",
      "Haolin Chen",
      "Long Cheng",
      "Kunpeng Liu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.17844",
    "paper_url": "https://arxiv.org/abs/2612.17844",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "olszowiec-2026",
    "title": "Planeswalkers: Grassmannian Learning for Parameter-Efficient Fine-Tuning",
    "authors": [
      "Pawel Olszowiec",
      "Michal Byra",
      "Grzegorz Gruszczynski",
      "Maciej Zelaszczyk",
      "Michal P. Karpowicz",
      "Neo Christopher Chung"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.17813",
    "paper_url": "https://arxiv.org/abs/2612.17813",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "chen-2026",
    "title": "READ: Evidence-Grounded Memorization Mitigation in Vision-Language Models",
    "authors": [
      "Zequn Chen",
      "Jingfen Zhang",
      "Siyuan Huang",
      "Hongcheng Wang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.17785",
    "paper_url": "https://arxiv.org/abs/2612.17785",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "nagarajan-2026",
    "title": "Transformer-in-Paper and The Next Word Lab: An open hands-on resource for language-model literacy",
    "authors": [
      "Vijayaraj Nagarajan",
      "Yingyos Jittayasothorn",
      "Rachel R. Caspi"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.17593",
    "paper_url": "https://arxiv.org/abs/2612.17593",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "lahiri-2026",
    "title": "Learning Without Looking Back: Spherical Prototype Routing and Chebyshev Adaptation for Domain-Incremental Learning",
    "authors": [
      "Soham Lahiri",
      "Bikash Santra"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.17312",
    "paper_url": "https://arxiv.org/abs/2612.17312",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "jafarizadeh-2026",
    "title": "When Gradient Agreement Misleads: Cross-Domain Transfer for Parameter-Efficient Adaptation of Grounding DINO",
    "authors": [
      "Iliya Jafarizadeh",
      "Amir Mahdi Sajjadi",
      "Sayeh Mirzaei"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.16824",
    "paper_url": "https://arxiv.org/abs/2612.16824",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "aharoni-2026",
    "title": "Implicit Orthogonal Routing in LoRA Merging",
    "authors": [
      "Gal Aharoni",
      "Lior Wolf"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.16644",
    "paper_url": "https://arxiv.org/abs/2612.16644",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "yu-2026",
    "title": "CS-LoRA: Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation",
    "authors": [
      "Jinglun Yu",
      "Yihao Ouyang",
      "Yichen Li",
      "Zixuan Yuan",
      "Zihao Wu",
      "Yuanquan Wang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.16596",
    "paper_url": "https://arxiv.org/abs/2612.16596",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "zhou-2026",
    "title": "Towards Robust Continual Learning with Semantic-Gradient Coherence",
    "authors": [
      "Zijie Zhou",
      "Wanxing Zhu",
      "Wangshu Ma",
      "Qihe Liu",
      "Shijie Zhou",
      "Jiguo Yu",
      "Fei Ye"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.16430",
    "paper_url": "https://arxiv.org/abs/2612.16430",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "goel-2026",
    "title": "Do Motion Representations Actually Capture Motion?",
    "authors": [
      "Rajeev Goel",
      "Utkarsh Nath",
      "Utkrisht Nath",
      "Shrinu Kushagra",
      "Pavan K. Turaga",
      "Tejaswi Gowda"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.16199",
    "paper_url": "https://arxiv.org/abs/2612.16199",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "bommer-2026",
    "title": "Can we intervene in a Deep Learning Weather Prediction Model? --- Opportunities and Perspectives",
    "authors": [
      "Philine L. Bommer",
      "Marlene Kretschmer",
      "Anna Hedström",
      "Emma Kasteleyn",
      "Ana Lucic",
      "Fiona R. Spuler",
      "Fanny Lehmann",
      "Marina Marie-Claire Höhne"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.16160",
    "paper_url": "https://arxiv.org/abs/2612.16160",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "he-2026",
    "title": "MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design",
    "authors": [
      "Yongjun He",
      "Boran Han",
      "Annan Yu",
      "Yu Huang",
      "Xiyuan Zhang",
      "Bernie Wang",
      "Shuai Zhang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.15467",
    "paper_url": "https://arxiv.org/abs/2612.15467",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "zhu-2026",
    "title": "Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups",
    "authors": [
      "Di Zhu",
      "Zihan Chen",
      "Lei Nico Zheng"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.15369",
    "paper_url": "https://arxiv.org/abs/2612.15369",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "yu-2026",
    "title": "Rank Directions Matter: Retaining, Reallocating, and Reactivating LoRA Directions for Continual Learning",
    "authors": [
      "Hao Yu",
      "Quan Cheng",
      "Lijun Zhang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.15207",
    "paper_url": "https://arxiv.org/abs/2612.15207",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "goyal-2026",
    "title": "CoSTA: Conversation State-Aware Routing for Multi-Turn Assistants",
    "authors": [
      "Bhavyaa Goyal",
      "Kartik Basavaraj Angadi",
      "Wiktor Sobanski",
      "Sourav Verma",
      "Hooman Sedghamiz",
      "Knarig Arabshian",
      "Sadegh Mohammadi"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.15189",
    "paper_url": "https://arxiv.org/abs/2612.15189",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "lv-2026",
    "title": "Multi-LoRA Training: Synchronization Is All Devices Don't Need",
    "authors": [
      "Nemo Lv",
      "Rio Yang",
      "Nolan Ho",
      "Steven Chiang",
      "Kieran Liu",
      "Atlas Zeng",
      "Bosong Yang",
      "Andrew Chen",
      "Pony Ma"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.15016",
    "paper_url": "https://arxiv.org/abs/2612.15016",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "gu-2026",
    "title": "Lock the Start, Soften the Rest: Split-Position Knowledge Distillation for Input-Free Continual Learning",
    "authors": [
      "Zhiyuan Gu",
      "Qinglin Ye",
      "Yu Fu",
      "Shilong Xu",
      "Xingyu Guo",
      "Wenchao Du",
      "Mingxue Liao"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.14931",
    "paper_url": "https://arxiv.org/abs/2612.14931",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "xiong-2026",
    "title": "LoST: Localized Sparse Fine-Tuning for Large-Scale Pre-Trained Models",
    "authors": [
      "Zijun Xiong",
      "Xianchao Guan",
      "Zheng Zhang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.14563",
    "paper_url": "https://arxiv.org/abs/2612.14563",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "naske-2026",
    "title": "A Systematic Study of Dysarthric Speech Recognition across Etiologies and Severity Levels",
    "authors": [
      "Elias Naske",
      "Ling Sun",
      "Benjamin Glidden",
      "Shuju Shi"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.13859",
    "paper_url": "https://arxiv.org/abs/2612.13859",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "dutt-2026",
    "title": "Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation",
    "authors": [
      "Niladri Shekhar Dutt",
      "Hyeonho Jeong",
      "Niloy J. Mitra",
      "Jakub Fiser"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.13678",
    "paper_url": "https://arxiv.org/abs/2612.13678",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "pham-2026",
    "title": "Adaptive SLM-Based Guardrails via Hybrid Loss LoRA Fine-tuning for Adversarial Robustness",
    "authors": [
      "Tran Sinh Phuong Pham"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.12682",
    "paper_url": "https://arxiv.org/abs/2612.12682",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "yu-2026",
    "title": "From Generalization to Adaptation: Rolling-Origin Subject-Specific Continual Learning for EEG Foundation Models",
    "authors": [
      "Baijia Yu",
      "Kanglei Zhou",
      "Dongyang Li",
      "Liyuan Wang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.12572",
    "paper_url": "https://arxiv.org/abs/2612.12572",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "wang-2026",
    "title": "Variance-Restored Associative Right-Whitening for Continual Low-Rank Adaptation of Large Language Models",
    "authors": [
      "YongShun Wang",
      "Yong Ma"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.12461",
    "paper_url": "https://arxiv.org/abs/2612.12461",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "yu-2026",
    "title": "SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents",
    "authors": [
      "Qiang Yu",
      "Chuanyi Liu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.12436",
    "paper_url": "https://arxiv.org/abs/2612.12436",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "jamali-2026",
    "title": "SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi",
    "authors": [
      "Mubashir Ali Jamali",
      "Danish Mahdi"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.11651",
    "paper_url": "https://arxiv.org/abs/2612.11651",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "huang-2026",
    "title": "Post-training LLMs could have parameter updates with power-law decayed spectra under Hadamard division",
    "authors": [
      "Qiushi Huang",
      "Yu Zhang",
      "Yang Chen",
      "Shuhao Chen",
      "Haonan Hu",
      "Yunhao Gou",
      "Bo Wu",
      "Tom Ko",
      "Yuhua Qian",
      "Lilian Tang",
      "Qiang Yang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.11315",
    "paper_url": "https://arxiv.org/abs/2612.11315",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "boros-2026",
    "title": "From Raw Text to Universal Dependencies Revisited: Monolingual Versus Multilingual Models Using Parameter-Efficient Training",
    "authors": [
      "Tiberiu Boros",
      "Radu Chivereanu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.10975",
    "paper_url": "https://arxiv.org/abs/2612.10975",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "sun-2026",
    "title": "Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits",
    "authors": [
      "Zhaoqun Sun",
      "Ningyi Xie",
      "Jinshan Zhang",
      "Jiaqi Liu",
      "Wending Zhao"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.10917",
    "paper_url": "https://arxiv.org/abs/2612.10917",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "mao-2026",
    "title": "Lightweight Structured Chain-of-Thought Learning for Low-Resource Taiwanese Hokkien ASR",
    "authors": [
      "Wei-Jun Mao",
      "Kuan-Tang Huang",
      "Tien-Hong Lo",
      "Yung-Chang Hsu",
      "Berlin Chen"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.10578",
    "paper_url": "https://arxiv.org/abs/2612.10578",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "ji-2026",
    "title": "PaCoLA: Guiding Low-Rank Adaptation with Paired-Prototype Completion for Visual Recognition with Missing Modalities",
    "authors": [
      "Yuqi Ji",
      "Junjie Ke",
      "Kaifan Zhang",
      "Jun Liu",
      "Bo Han",
      "Lihuo He",
      "Yu Zheng",
      "Jie Li",
      "Sicheng Zhao"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.10402",
    "paper_url": "https://arxiv.org/abs/2612.10402",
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
    "added_date": "2026-12-14"
  },
  {
    "id": "li-2026",
    "title": "HERA: High Effective Rank Adaptation via Kronecker-Structured Bases for Parameter-Efficient Fine-Tuning",
    "authors": [
      "Changya Li",
      "Xiaotong Zhang",
      "Haotian Gao",
      "Feng Zhang",
      "Hongjian Gan",
      "Han Liu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.10249",
    "paper_url": "https://arxiv.org/abs/2612.10249",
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
    "added_date": "2026-12-14"
  }
]
```
