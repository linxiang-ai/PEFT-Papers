# New arXiv PEFT papers — 2026-12-21

_Window: last 7 days. Queries:_
- `parameter-efficient fine-tuning`
- `LoRA fine-tuning`
- `adapter tuning`
- `prompt tuning large language model`
- `low-rank adaptation`

Total new (deduped against papers.json): **35**.

## Candidates

### SAE-Locked LoRA: Edit-Specific Sparse-Feature Gradient Routing for Low-Interference Knowledge Editing
- **Authors**: Rifat Rafiuddin, Faria Zarin Subah
- **arXiv**: [2612.31107](http://arxiv.org/abs/2612.31107v1)
- **Published**: 2026-12-18
- **Categories**: cs.AI, cs.LG

> Knowledge edits should change a requested behavior without perturbing unrelated behavior, yet a low-rank adapter can alter broad internal directions despite updating few parameters. We introduce SAE-Locked LoRA, which uses a frozen sparse autoencoder as an edit-specific coordinate system for LoRA op...

### Defending Against a Diverse Attack Vector with Low-Rank Adaptation (LoRA) Adapters
- **Authors**: Chris Tava
- **arXiv**: [2612.30999](http://arxiv.org/abs/2612.30999v1)
- **Published**: 2026-12-18
- **Categories**: cs.CR, cs.CL, cs.LG

> Adaptive red teaming trains an attacker to find failures in a defender. A previous experiment showed that successful attacker training can narrow the generated attack distribution. This work includes providing a reward to the attacker to maintain a broad attack array. Then it was up to the defenders...

### FALQON-AMP: Noise Injection for Automatic MXFP8/NVFP4 Mixed-Precision in Fused LoRA
- **Authors**: Myeonghwan Ahn, Sungjoo Yoo
- **arXiv**: [2612.30441](http://arxiv.org/abs/2612.30441v1)
- **Published**: 2026-12-18
- **Categories**: cs.LG

> Parameter-efficient fine-tuning (PEFT) methods have been introduced, including FALQON, which employs fused math and per-tensor FP8 matrix multiplication for efficient PEFT. In this paper, we extend FALQON to per-layer mixed-precision over MXFP8 and NVFP4 formats. We first present a framework that su...

### Small Coding Agents Fail at the Edit, Not the Search: An Error Budget for Gemma 4 on Grader-Faithful Software Tasks
- **Authors**: Harsh Patel
- **arXiv**: [2612.30224](http://arxiv.org/abs/2612.30224v1)
- **Published**: 2026-12-18
- **Categories**: cs.SE, cs.LG

> Small language models that run on a single consumer GPU are widely expected to fail at repository-level software tasks because they cannot navigate a codebase. I test this for the two smallest Gemma 4 models, E2B and E4B, on 100 issue-resolution tasks from 15 small and mid-sized Python libraries. Ev...

### Attribution Without Action: Why Gradient-Based Data Curation Fails for Cross-Protein Fitness Prediction
- **Authors**: Betty Xiong, Russ B Altman
- **arXiv**: [2612.30071](http://arxiv.org/abs/2612.30071v1)
- **Published**: 2026-12-18
- **Categories**: cs.AI

> Data curation has improved model training in natural language processing and vision, and gradient-based data attribution offers a principled way to identify training examples that help or hurt a target prediction. We test one specific instance of this premise for cross-protein variant-effect predict...

### I-CVA: Identity-Initialized Cross-View Adaptation for Compact Multimodal Models
- **Authors**: Tejas Vyas, Christopher Indris, Leihan Chen, Alaa Asfour, Guanghui Wang
- **arXiv**: [2612.30038](http://arxiv.org/abs/2612.30038v1)
- **Published**: 2026-12-18
- **Categories**: cs.CV

> Compact multimodal language models struggle with spatial and cross-view reasoning, and parameter-efficient fine-tuning, the affordable remedy, can damage the pretrained model. On Gemma-4-E4B-it, LoRA trained on multi-image spatial data degrades all five benchmarks we evaluate, costing 10.67 points o...

### Fair-LoRA: A Unified LoRA Framework for Fairness-Aware Medical Vision-Language Model Fine-Tuning
- **Authors**: Zijian Gu, Yuxi Liu, Zhenhao Zhang, Peng Wang, Qianhong Zhao, Song Wang, Jiang Bian
- **arXiv**: [2612.29898](http://arxiv.org/abs/2612.29898v1)
- **Published**: 2026-12-18
- **Categories**: cs.CV, cs.LG

> Vision-language models (VLMs) show strong promise for medical diagnosis, yet fine-tuning on demographically imbalanced clinical datasets can amplify performance disparities across patient subgroups. Moreover, many existing fairness interventions rely on full-model fine-tuning, which is often impract...

### How Many Adapters Does a Mixture-of-Experts Model Need? Shared Expert Adapters for Efficient Tuning and Multi-Tenant Serving
- **Authors**: Ziyue Liu, Rui Lin, Xiaowen Lin, Haonan Wang, Ning Zhou, An Xu
- **arXiv**: [2612.29764](http://arxiv.org/abs/2612.29764v1)
- **Published**: 2026-12-17
- **Categories**: cs.LG, cs.AI

> In Mixture-of-Experts (MoE) models, the expert layers hold most of the parameters and should therefore be the main target of parameter-efficient fine-tuning. The most natural way is to apply low-rank adaptation (LoRA) to each expert, giving every expert its own adapters trained on the tokens it rece...

### Capability-Preserving Payload Injection in Open-Weight LLMs: Vulnerability Characterization, Limits, and Defense
- **Authors**: Rodolphe Picot, Ahmad Shahnejat Bushehri, Felipe Gohring de Magalhães, Nina Sutre, Maroua Ben Atti, Alejandro Quintero, Gabriela Nicolescu
- **arXiv**: [2612.29739](http://arxiv.org/abs/2612.29739v1)
- **Published**: 2026-12-17
- **Categories**: cs.CR, cs.CL, cs.LG

> The growing adoption of open-weight large language models (LLMs) from public repositories introduces a supply-chain security risk. A checkpoint may preserve its expected capabilities while concealing dormant, trigger-dependent behaviors. We systematically characterize the vulnerability of open-weigh...

### TriAD: A Tri-Mode Autoregressive-Diffusion Language Model
- **Authors**: Yong Liu, Yeonjoon Jung, Xiaoyou Wu, Yuxuan Lou, Scott Hoang, Ajay Jaiswal, Faith Ilhan, Han-byul Kim, Lauren Hannah, Richa Dixit, Minsik Cho, Cho-Jui Hsieh, Yingyan Celine Lin
- **arXiv**: [2612.29567](http://arxiv.org/abs/2612.29567v1)
- **Published**: 2026-12-17
- **Categories**: cs.CL, cs.AI

> Standard autoregressive (AR) decoding generates one token per sequence per forward pass, limiting throughput. Diffusion language models predict multiple tokens in parallel, but many AR-to-diffusion conversion methods rely on costly full fine-tuning. We investigate whether low-rank updates can recove...

### Transfer Learning of a Neural Ship Hydrodynamics Surrogate across Vessel Families
- **Authors**: Kirsten Odendaal, George Drakoulas
- **arXiv**: [2612.29083](http://arxiv.org/abs/2612.29083v1)
- **Published**: 2026-12-17
- **Categories**: cs.LG, cs.CE, physics.flu-dyn

> Neural surrogates predict the hydrodynamics of a ship hull in a fraction of a second. Extending a surrogate to a new vessel type still requires a new set of costly simulations. Transfer learning can reduce this cost, but for ships it is unclear whether hull pressure and the free-surface wave field t...

### Robuster SAM: Robustifying Segment Anything through Attack-Conditioned Low-Rank Capacity Allocation
- **Authors**: Qi Song, Yingjie Lu, Ziyuan Luo, Ka Chun Cheung, Simon See, Renjie Wan
- **arXiv**: [2612.29075](http://arxiv.org/abs/2612.29075v1)
- **Published**: 2026-12-17
- **Categories**: cs.CV

> The Segment Anything Model (SAM) has demonstrated strong zero-shot promptable segmentation, but remains vulnerable to white-box adversarial perturbations. Full-model adversarial training is computationally expensive and may degrade the general representation that makes SAM broadly useful. Low-rank a...

### Evaluating the Potential of Small Language Models to Support Mathematics Education
- **Authors**: Eleni A. Dimitriadou, Michail N. Giannakos
- **arXiv**: [2612.28878](http://arxiv.org/abs/2612.28878v1)
- **Published**: 2026-12-17
- **Categories**: cs.AI

> Small Language Models (SLMs) offer opportunities for resource-efficient AI applications in education, yet their capacity to support pedagogically meaningful tasks remains underexplored. Grounded in formative feedback and conceptual change theories, this study evaluates three SLMs in mathematical pro...

### Weights Aren not Enough: Weight-Space LoRA Backdoor Detection Measures Training Distribution, Not Backdoors
- **Authors**: Srivathsa H. Honyal, Pranav M Pawar, Mithun Mukherjee, Raja M
- **arXiv**: [2612.28778](http://arxiv.org/abs/2612.28778v1)
- **Published**: 2026-12-17
- **Categories**: cs.CR, cs.AI

> Public hubs such as Hugging Face host numerous low-rank adaptation (LoRA) adapters from unverified sources, raising security concerns. Backdoored adapters behave normally until a hidden trigger appears, producing an attacker-selected output. Weight-space detectors identify such adapters without exec...

### Tangent Geometry Structures Fine-Tuning Forgetting
- **Authors**: Ido Nitzan Hidekel, Dan Raviv
- **arXiv**: [2612.28623](http://arxiv.org/abs/2612.28623v1)
- **Published**: 2026-12-17
- **Categories**: cs.LG

> Fine-tuning can degrade capabilities that a model acquired before adaptation, but it is usually unclear before training which capabilities will be affected. We study this problem in the model's local tangent space and show that forgetting has a structured geometry there. Under gradient flow, the cha...

### Conceptual Plasticity for Online Domain-Incremental Vision Learning
- **Authors**: Shruthi Gowda, Ashhar Aziz, Elahe Arani, Bahram Zonooz
- **arXiv**: [2612.28597](http://arxiv.org/abs/2612.28597v1)
- **Published**: 2026-12-17
- **Categories**: cs.CV

> Learning in the wild requires vision models to adapt online to non-stationary data while staying robust to distribution shift. In this setting, each data sample is observed once and past data cannot be stored, making naive fine-tuning of pretrained models prone to forgetting and weak cross-domain ge...

### GFM-UIB: Unlearning for Graph Foundation Models via Information Bottleneck
- **Authors**: Junhua Shi, Qingyun Sun, Haonan Yuan, Jianxin Li
- **arXiv**: [2612.28435](http://arxiv.org/abs/2612.28435v1)
- **Published**: 2026-12-17
- **Categories**: cs.LG

> While Graph Foundation Models (GFMs) have achieved notable progress recently, their lack of forgetting capabilities restricts deployment in privacy-sensitive applications. Information Bottleneck (IB) is naturally suited to unlearning: suppressing information specific to the forget set as irrelevant ...

### View-aware Semi-supervised Multi-task Learning Framework for Fetal Cardiac Ultrasound
- **Authors**: Qiujin Wang, Wenzheng Huang, Jiachen Yuan, Zhennong Chen, Silvia Spinato, Netzahualcoyotl Hernandez-Cruz
- **arXiv**: [2612.28165](http://arxiv.org/abs/2612.28165v1)
- **Published**: 2026-12-17
- **Categories**: cs.CV, cs.AI

> Fetal cardiac ultrasound interpretation is particularly challenging for semi-supervised learning due to small, low-contrast structures, substantial variation in fetal pose, acoustic shadowing, and the scarcity of labeled data. We present a View-Aware Semi-supervised Multi-Task(VAST) framework for fe...

### Structured Brain-to-Image Decoding via Manifold Alignment
- **Authors**: Zhiqi Lin, Yanning Wu, Wei Chen, Delu Zeng, Qibin Zhao, Min Chen, Jonathan M. Garibaldi
- **arXiv**: [2612.27718](http://arxiv.org/abs/2612.27718v1)
- **Published**: 2026-12-17
- **Categories**: eess.IV, cs.LG

> Decoding visual information from human brain activity into images remains a challenging problem. Existing deep learning approaches often rely on end-to-end regression, which lacks a formalization of the structural assumptions underlying effective decoding. To bridge this gap, this paper presents a s...

### Robust Class-Incremental Learning from Noisy Data
- **Authors**: Danishjeet Singh, Maorong Wang, Nicolas Michel, Jiangpeng He
- **arXiv**: [2612.27500](http://arxiv.org/abs/2612.27500v1)
- **Published**: 2026-12-16
- **Categories**: cs.LG

> Pre-trained model-based class-incremental learning (PTM-CIL) adapts a frozen pre-trained backbone to learn new classes through prompts or low-rank adaptation (LoRA), and it does not keep data from earlier tasks. Existing PTM-CIL methods assume that the training labels are clean and correct. We study...

### Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control
- **Authors**: Qihang Chen, Tengjie Li, Hongwei Lu, Shikui Tu
- **arXiv**: [2612.26909](http://arxiv.org/abs/2612.26909v1)
- **Published**: 2026-12-16
- **Categories**: cs.RO, cs.LG

> A robot policy can encode its arm pose more accurately yet fail more often when deployed from an unfamiliar starting configuration. We investigate this discrepancy in $π_{0.5}$ through paired closed-loop manipulation rollouts spanning auxiliary objectives, supervision interfaces, and adaptation regi...

### Hierarchical Semantic Distribution Adaptation for Cross-National Survey Response Prediction
- **Authors**: Jinguang Gu, Zixiang Meng, Haijiang Liu
- **arXiv**: [2612.26457](http://arxiv.org/abs/2612.26457v1)
- **Published**: 2026-12-16
- **Categories**: cs.AI, cs.CL, cs.CY

> Large-scale value surveys inform research and policy but are costly and time-intensive. Advances in large language models (LLMs) enable efficient automatic prediction of group-level response distributions for preliminary testing. Prior work explores prompting and fine-tuning language models for simu...

### LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models
- **Authors**: Wenshuai Yao, Yuannuo Feng, Yizhe Chen, Wenyong Zhou
- **arXiv**: [2612.26350](http://arxiv.org/abs/2612.26350v1)
- **Published**: 2026-12-16
- **Categories**: cs.LG

> Looped Transformers increase effective depth by applying the same layers repeatedly to each token. A prediction from an early loop lets the model start processing the next token while later loops finish the current one. Predicting several tokens at once could hide more decoding latency, but an early...

### SP-LoRA: Functional Subspace Decomposition for Stable-Plastic LoRA-based Continual Learning
- **Authors**: Junkang Liu, Fanhua Shang, Jin Liu, Hongying Liu
- **arXiv**: [2612.26269](http://arxiv.org/abs/2612.26269v1)
- **Published**: 2026-12-16
- **Categories**: cs.LG, cs.AI, stat.ML

> Continual learning (CL) aims to adapt models to evolving tasks while preserving previously acquired knowledge. With the emergence of parameter-efficient fine-tuning (PEFT), Low-Rank Adaptation (LoRA) has become a promising approach for continual adaptation of large pretrained models. However, existi...

### Spatial-temporal Attributes Enhanced Prompt Weighting and Fusion for Video Recognition
- **Authors**: Weilin Qiu, Kaiyan Cao, Andy Jin-Hua Ma
- **arXiv**: [2612.26227](http://arxiv.org/abs/2612.26227v1)
- **Published**: 2026-12-16
- **Categories**: cs.CV

> Adapting large-scale vision-language models (VLMs) such as CLIP to video understanding has drawn increasing attention. Prompt tuning offers an efficient and promising way to adapt VLMs to this task. While existing methods propose to enrich textual information over simple textual templates via large ...

### CAMERA: Coverage-Aware Multimodal Enterprise Risk Assessment
- **Authors**: Yuyang Shen, Dingcheng Liu, Peng Wang, Pan Wei, Shan Dai
- **arXiv**: [2612.26148](http://arxiv.org/abs/2612.26148v1)
- **Published**: 2026-12-16
- **Categories**: cs.LG

> Financial statements can lag behind changes in operating conditions, while news coverage may omit details relevant to corporate risk. Publicly available visual evidence, such as photographs of production facilities and warehouses, can expose physical operating conditions omitted from disclosures. Ye...

### Generative vs. Embedding-Based Emotion Recognition in Dialogue: The Role of Symbolic Multimodal Cues
- **Authors**: Prajwal Vijay Kajare, Vivek Sapkal, Priyanshu Priya, Bikash Santra, Asif Ekbal
- **arXiv**: [2612.25920](http://arxiv.org/abs/2612.25920v1)
- **Published**: 2026-12-16
- **Categories**: cs.CL

> Emotion recognition in conversation (ERC) requires inferring affect that is often implicit, context-dependent, and unevenly distributed across classes. Large language model (LLM) approaches enrich transcripts with history, emotion interpretations, and retrieved demonstrations, but it remains unclear...

### Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers
- **Authors**: Sam Isac Aegerter, Lorenz K. Müller, Jiawei Zhuang, Lukas Cavigelli
- **arXiv**: [2612.25687](http://arxiv.org/abs/2612.25687v1)
- **Published**: 2026-12-16
- **Categories**: cs.CL, cs.AI, cs.LG

> Linear-attention language models compress their input into a fixed-size state and while processing tokens must decide what information to retain. Such compressed attention models are particularly attractive for long form generation as in agentic workloads. An advance hint or question, as is availabl...

### Dual-Null LoRA: Decoupling Fine-Tuning Updates from Safety Alignment
- **Authors**: Markus Hisch, Yi Ren, Yarin Gal, Lin Li
- **arXiv**: [2612.25563](http://arxiv.org/abs/2612.25563v1)
- **Published**: 2026-12-15
- **Categories**: cs.LG, cs.AI, cs.CL

> The safety alignment of large language models, typically established as part of post-training pipelines, is known to degrade under subsequent fine-tuning. This phenomenon occurs not only when fine-tuning on harmful examples but also when using harmless, domain-specific utility data. We use recent de...

### What Validation Misses: Evaluating Low-Rank Adaptation of DINOv2 for Aerial Semantic Segmentation
- **Authors**: Amirmohammad Montazeri, L. Minh Dang, Hyeonjoon Moon
- **arXiv**: [2612.24184](http://arxiv.org/abs/2612.24184v2)
- **Published**: 2026-12-15
- **Categories**: cs.CV, eess.IV

> Foundation models such as DINOv2 are adapted to aerial image segmentation by full or parameter-efficient fine-tuning, such as low-rank adaptation (LoRA). Choices between them are usually made, and often reported, on validation, because benchmarks such as LoveDA withhold test labels. We test whether ...

### Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety
- **Authors**: Mickel Liu, Arman Zharmagambetov, Liwei Jiang, Jacqueline He, Luke Zettlemoyer, Natasha Jaques
- **arXiv**: [2612.23707](http://arxiv.org/abs/2612.23707v1)
- **Published**: 2026-12-15
- **Categories**: cs.LG

> Language models may refuse a harmful request when asked outright, but will often respond when an adversary decomposes the goal across multiple turns and adapts each follow-up to the model's prior replies. Static multi-turn safety datasets become off-policy as the defender updates. Online self-play e...

### WaMod: Visually Conditioned Weight-Aware Modulation for Vision-Language Models
- **Authors**: Zhuoqun Zhang, Zhengqin Xu, Junxin Lu, Dan Zeng
- **arXiv**: [2612.23630](http://arxiv.org/abs/2612.23630v2)
- **Published**: 2026-12-15
- **Categories**: cs.CV

> Large-scale vision-language models have demonstrated strong cross-modal representation capabilities through large-scale image-text pre-training, yet effectively adapting them to downstream scenarios remains challenging. Existing methods mainly adapt either the feature space through prompt learning o...

### UniMS: Unified Bidirectional Modeling of Molecules and Mass Spectra
- **Authors**: Yanting Li, Lei Wang, Wen-Cai Ye, Enyan Dai, Li Liu
- **arXiv**: [2612.23572](http://arxiv.org/abs/2612.23572v1)
- **Published**: 2026-12-15
- **Categories**: cs.AI, cs.LG

> Identifying unknown small molecules from tandem mass spectra and predicting spectra from molecular structures are complementary tasks with conflicting representation requirements: identification benefits from robustness to changing experimental conditions, whereas simulation must capture how collisi...

### Private Adapters Can Forget Without Changing: Shared Drift and Private Repair in Multi-Task PEFT
- **Authors**: Wanying Dou, Linkai Peng, Zhixiang Wang, Ziliang Hong, Alexander Misharin, Ulas Bagci
- **arXiv**: [2612.22920](http://arxiv.org/abs/2612.22920v1)
- **Published**: 2026-12-14
- **Categories**: cs.LG

> Freezing a task-specific adapter does not guarantee unchanged predictions when shared parameters remain trainable. In shared-private parameter-efficient fine-tuning, later tasks can change shared LoRA parameters and thereby alter an earlier task's predictive distribution. We call this change shared ...

### Recognition Without Refusal: Latent-Gated Safety Repair for Romanized Hindi and Hinglish in Tiny Aya
- **Authors**: Divyam Gupta
- **arXiv**: [2612.22788](http://arxiv.org/abs/2612.22788v1)
- **Published**: 2026-12-14
- **Categories**: cs.CL

> Hindi speakers write in Devanagari, in Roman script, and in Hinglish code-mixing, but safety alignment is trained mostly in English. We audit Tiny Aya Global on requests that are semantically matched across five forms and score replies with a three-judge panel validated against human labels. Attack ...

---

## Suggested papers.json entries (DRAFT — review before merging)

```json
[
  {
    "id": "rafiuddin-2026",
    "title": "SAE-Locked LoRA: Edit-Specific Sparse-Feature Gradient Routing for Low-Interference Knowledge Editing",
    "authors": [
      "Rifat Rafiuddin",
      "Faria Zarin Subah"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.31107",
    "paper_url": "https://arxiv.org/abs/2612.31107",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "tava-2026",
    "title": "Defending Against a Diverse Attack Vector with Low-Rank Adaptation (LoRA) Adapters",
    "authors": [
      "Chris Tava"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.30999",
    "paper_url": "https://arxiv.org/abs/2612.30999",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "ahn-2026",
    "title": "FALQON-AMP: Noise Injection for Automatic MXFP8/NVFP4 Mixed-Precision in Fused LoRA",
    "authors": [
      "Myeonghwan Ahn",
      "Sungjoo Yoo"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.30441",
    "paper_url": "https://arxiv.org/abs/2612.30441",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "patel-2026",
    "title": "Small Coding Agents Fail at the Edit, Not the Search: An Error Budget for Gemma 4 on Grader-Faithful Software Tasks",
    "authors": [
      "Harsh Patel"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.30224",
    "paper_url": "https://arxiv.org/abs/2612.30224",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "xiong-2026",
    "title": "Attribution Without Action: Why Gradient-Based Data Curation Fails for Cross-Protein Fitness Prediction",
    "authors": [
      "Betty Xiong",
      "Russ B Altman"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.30071",
    "paper_url": "https://arxiv.org/abs/2612.30071",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "vyas-2026",
    "title": "I-CVA: Identity-Initialized Cross-View Adaptation for Compact Multimodal Models",
    "authors": [
      "Tejas Vyas",
      "Christopher Indris",
      "Leihan Chen",
      "Alaa Asfour",
      "Guanghui Wang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.30038",
    "paper_url": "https://arxiv.org/abs/2612.30038",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "gu-2026",
    "title": "Fair-LoRA: A Unified LoRA Framework for Fairness-Aware Medical Vision-Language Model Fine-Tuning",
    "authors": [
      "Zijian Gu",
      "Yuxi Liu",
      "Zhenhao Zhang",
      "Peng Wang",
      "Qianhong Zhao",
      "Song Wang",
      "Jiang Bian"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.29898",
    "paper_url": "https://arxiv.org/abs/2612.29898",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "liu-2026",
    "title": "How Many Adapters Does a Mixture-of-Experts Model Need? Shared Expert Adapters for Efficient Tuning and Multi-Tenant Serving",
    "authors": [
      "Ziyue Liu",
      "Rui Lin",
      "Xiaowen Lin",
      "Haonan Wang",
      "Ning Zhou",
      "An Xu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.29764",
    "paper_url": "https://arxiv.org/abs/2612.29764",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "picot-2026",
    "title": "Capability-Preserving Payload Injection in Open-Weight LLMs: Vulnerability Characterization, Limits, and Defense",
    "authors": [
      "Rodolphe Picot",
      "Ahmad Shahnejat Bushehri",
      "Felipe Gohring de Magalhães",
      "Nina Sutre",
      "Maroua Ben Atti",
      "Alejandro Quintero",
      "Gabriela Nicolescu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.29739",
    "paper_url": "https://arxiv.org/abs/2612.29739",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "liu-2026",
    "title": "TriAD: A Tri-Mode Autoregressive-Diffusion Language Model",
    "authors": [
      "Yong Liu",
      "Yeonjoon Jung",
      "Xiaoyou Wu",
      "Yuxuan Lou",
      "Scott Hoang",
      "Ajay Jaiswal",
      "Faith Ilhan",
      "Han-byul Kim",
      "Lauren Hannah",
      "Richa Dixit",
      "Minsik Cho",
      "Cho-Jui Hsieh",
      "Yingyan Celine Lin"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.29567",
    "paper_url": "https://arxiv.org/abs/2612.29567",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "odendaal-2026",
    "title": "Transfer Learning of a Neural Ship Hydrodynamics Surrogate across Vessel Families",
    "authors": [
      "Kirsten Odendaal",
      "George Drakoulas"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.29083",
    "paper_url": "https://arxiv.org/abs/2612.29083",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "song-2026",
    "title": "Robuster SAM: Robustifying Segment Anything through Attack-Conditioned Low-Rank Capacity Allocation",
    "authors": [
      "Qi Song",
      "Yingjie Lu",
      "Ziyuan Luo",
      "Ka Chun Cheung",
      "Simon See",
      "Renjie Wan"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.29075",
    "paper_url": "https://arxiv.org/abs/2612.29075",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "dimitriadou-2026",
    "title": "Evaluating the Potential of Small Language Models to Support Mathematics Education",
    "authors": [
      "Eleni A. Dimitriadou",
      "Michail N. Giannakos"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.28878",
    "paper_url": "https://arxiv.org/abs/2612.28878",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "honyal-2026",
    "title": "Weights Aren not Enough: Weight-Space LoRA Backdoor Detection Measures Training Distribution, Not Backdoors",
    "authors": [
      "Srivathsa H. Honyal",
      "Pranav M Pawar",
      "Mithun Mukherjee",
      "Raja M"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.28778",
    "paper_url": "https://arxiv.org/abs/2612.28778",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "hidekel-2026",
    "title": "Tangent Geometry Structures Fine-Tuning Forgetting",
    "authors": [
      "Ido Nitzan Hidekel",
      "Dan Raviv"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.28623",
    "paper_url": "https://arxiv.org/abs/2612.28623",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "gowda-2026",
    "title": "Conceptual Plasticity for Online Domain-Incremental Vision Learning",
    "authors": [
      "Shruthi Gowda",
      "Ashhar Aziz",
      "Elahe Arani",
      "Bahram Zonooz"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.28597",
    "paper_url": "https://arxiv.org/abs/2612.28597",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "shi-2026",
    "title": "GFM-UIB: Unlearning for Graph Foundation Models via Information Bottleneck",
    "authors": [
      "Junhua Shi",
      "Qingyun Sun",
      "Haonan Yuan",
      "Jianxin Li"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.28435",
    "paper_url": "https://arxiv.org/abs/2612.28435",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "wang-2026",
    "title": "View-aware Semi-supervised Multi-task Learning Framework for Fetal Cardiac Ultrasound",
    "authors": [
      "Qiujin Wang",
      "Wenzheng Huang",
      "Jiachen Yuan",
      "Zhennong Chen",
      "Silvia Spinato",
      "Netzahualcoyotl Hernandez-Cruz"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.28165",
    "paper_url": "https://arxiv.org/abs/2612.28165",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "lin-2026",
    "title": "Structured Brain-to-Image Decoding via Manifold Alignment",
    "authors": [
      "Zhiqi Lin",
      "Yanning Wu",
      "Wei Chen",
      "Delu Zeng",
      "Qibin Zhao",
      "Min Chen",
      "Jonathan M. Garibaldi"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.27718",
    "paper_url": "https://arxiv.org/abs/2612.27718",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "singh-2026",
    "title": "Robust Class-Incremental Learning from Noisy Data",
    "authors": [
      "Danishjeet Singh",
      "Maorong Wang",
      "Nicolas Michel",
      "Jiangpeng He"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.27500",
    "paper_url": "https://arxiv.org/abs/2612.27500",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "chen-2026",
    "title": "Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control",
    "authors": [
      "Qihang Chen",
      "Tengjie Li",
      "Hongwei Lu",
      "Shikui Tu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.26909",
    "paper_url": "https://arxiv.org/abs/2612.26909",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "gu-2026",
    "title": "Hierarchical Semantic Distribution Adaptation for Cross-National Survey Response Prediction",
    "authors": [
      "Jinguang Gu",
      "Zixiang Meng",
      "Haijiang Liu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.26457",
    "paper_url": "https://arxiv.org/abs/2612.26457",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "yao-2026",
    "title": "LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models",
    "authors": [
      "Wenshuai Yao",
      "Yuannuo Feng",
      "Yizhe Chen",
      "Wenyong Zhou"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.26350",
    "paper_url": "https://arxiv.org/abs/2612.26350",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "liu-2026",
    "title": "SP-LoRA: Functional Subspace Decomposition for Stable-Plastic LoRA-based Continual Learning",
    "authors": [
      "Junkang Liu",
      "Fanhua Shang",
      "Jin Liu",
      "Hongying Liu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.26269",
    "paper_url": "https://arxiv.org/abs/2612.26269",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "qiu-2026",
    "title": "Spatial-temporal Attributes Enhanced Prompt Weighting and Fusion for Video Recognition",
    "authors": [
      "Weilin Qiu",
      "Kaiyan Cao",
      "Andy Jin-Hua Ma"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.26227",
    "paper_url": "https://arxiv.org/abs/2612.26227",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "shen-2026",
    "title": "CAMERA: Coverage-Aware Multimodal Enterprise Risk Assessment",
    "authors": [
      "Yuyang Shen",
      "Dingcheng Liu",
      "Peng Wang",
      "Pan Wei",
      "Shan Dai"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.26148",
    "paper_url": "https://arxiv.org/abs/2612.26148",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "kajare-2026",
    "title": "Generative vs. Embedding-Based Emotion Recognition in Dialogue: The Role of Symbolic Multimodal Cues",
    "authors": [
      "Prajwal Vijay Kajare",
      "Vivek Sapkal",
      "Priyanshu Priya",
      "Bikash Santra",
      "Asif Ekbal"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.25920",
    "paper_url": "https://arxiv.org/abs/2612.25920",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "aegerter-2026",
    "title": "Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers",
    "authors": [
      "Sam Isac Aegerter",
      "Lorenz K. Müller",
      "Jiawei Zhuang",
      "Lukas Cavigelli"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.25687",
    "paper_url": "https://arxiv.org/abs/2612.25687",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "hisch-2026",
    "title": "Dual-Null LoRA: Decoupling Fine-Tuning Updates from Safety Alignment",
    "authors": [
      "Markus Hisch",
      "Yi Ren",
      "Yarin Gal",
      "Lin Li"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.25563",
    "paper_url": "https://arxiv.org/abs/2612.25563",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "montazeri-2026",
    "title": "What Validation Misses: Evaluating Low-Rank Adaptation of DINOv2 for Aerial Semantic Segmentation",
    "authors": [
      "Amirmohammad Montazeri",
      "L. Minh Dang",
      "Hyeonjoon Moon"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.24184",
    "paper_url": "https://arxiv.org/abs/2612.24184",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "liu-2026",
    "title": "Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety",
    "authors": [
      "Mickel Liu",
      "Arman Zharmagambetov",
      "Liwei Jiang",
      "Jacqueline He",
      "Luke Zettlemoyer",
      "Natasha Jaques"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.23707",
    "paper_url": "https://arxiv.org/abs/2612.23707",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "zhang-2026",
    "title": "WaMod: Visually Conditioned Weight-Aware Modulation for Vision-Language Models",
    "authors": [
      "Zhuoqun Zhang",
      "Zhengqin Xu",
      "Junxin Lu",
      "Dan Zeng"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.23630",
    "paper_url": "https://arxiv.org/abs/2612.23630",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "li-2026",
    "title": "UniMS: Unified Bidirectional Modeling of Molecules and Mass Spectra",
    "authors": [
      "Yanting Li",
      "Lei Wang",
      "Wen-Cai Ye",
      "Enyan Dai",
      "Li Liu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.23572",
    "paper_url": "https://arxiv.org/abs/2612.23572",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "dou-2026",
    "title": "Private Adapters Can Forget Without Changing: Shared Drift and Private Repair in Multi-Task PEFT",
    "authors": [
      "Wanying Dou",
      "Linkai Peng",
      "Zhixiang Wang",
      "Ziliang Hong",
      "Alexander Misharin",
      "Ulas Bagci"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.22920",
    "paper_url": "https://arxiv.org/abs/2612.22920",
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
    "added_date": "2026-12-21"
  },
  {
    "id": "gupta-2026",
    "title": "Recognition Without Refusal: Latent-Gated Safety Repair for Romanized Hindi and Hinglish in Tiny Aya",
    "authors": [
      "Divyam Gupta"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.22788",
    "paper_url": "https://arxiv.org/abs/2612.22788",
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
    "added_date": "2026-12-21"
  }
]
```
