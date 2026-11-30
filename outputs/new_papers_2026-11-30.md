# New arXiv PEFT papers — 2026-11-30

_Window: last 7 days. Queries:_
- `parameter-efficient fine-tuning`
- `LoRA fine-tuning`
- `adapter tuning`
- `prompt tuning large language model`
- `low-rank adaptation`

Total new (deduped against papers.json): **28**.

## Candidates

### PerLIC: Learned Lossless Compression with Small Integer CPU Decoders
- **Authors**: Daxin Li, Kai Wang, Yuanchao Bai, Yujia Chen, Wenbo Zhao, Junjun Jiang, Xianming Liu
- **arXiv**: [2611.37389](http://arxiv.org/abs/2611.37389v1)
- **Published**: 2026-11-27
- **Categories**: cs.CV

> Classical lossless codecs such as JPEG XL decode quickly and exactly on a CPU, which every device has. The best learned codecs reach lower bitrates but run floating-point networks on a GPU; a probability mismatch with the encoder can then break decoding, and a network small enough to decode in integ...

### Adaptable multimodal Key Information Extraction from Screenshots: Combining Vision and Language Information
- **Authors**: Arjun Nepal, Tobias Bocklet
- **arXiv**: [2611.37351](http://arxiv.org/abs/2611.37351v1)
- **Published**: 2026-11-27
- **Categories**: cs.IR, cs.AI, cs.CL, cs.CV

> Structured information extraction from visually rich documents is increasingly important for automating document-centric workflows, where relevant information is often embedded in screenshots from mobile applications, wearable devices, and machine interfaces. This paper investigates multimodal key i...

### FedRCA: Rank-Conjugate Adaptation for Heterogeneous-Rank Federated LoRA
- **Authors**: Yiming Chen, Zheng Jiang, Lifeng Sun
- **arXiv**: [2611.37101](http://arxiv.org/abs/2611.37101v1)
- **Published**: 2026-11-27
- **Categories**: cs.LG, cs.DC

> Federated low-rank adaptation enables practical fine-tuning of large models without sharing private data or communicating full model updates. In real deployments, clients may be assigned different LoRA ranks, but existing heterogeneous-rank methods largely treat this variation as a tensor-shape prob...

### Pub2FedIE: Public biomedical adapter preparation for efficient federated clinical information extraction with large language models
- **Authors**: Tianle Cao, Anran Li, Hua Xu, Qingyu Chen
- **arXiv**: [2611.37057](http://arxiv.org/abs/2611.37057v1)
- **Published**: 2026-11-27
- **Categories**: cs.CL, cs.LG

> Clinical information extraction (IE) converts unstructured clinical narratives into structured patient information. Adapting large language models (LLMs) for IE requires task-specific annotations that are difficult to pool across institutions. Federated learning enables collaborative LLM adaptation ...

### Collaboration through Diversity and Specialization via Orthogonality for Improved LoRA-based MoE
- **Authors**: Fuli Qiao, Mehrdad Mahdavi
- **arXiv**: [2611.36481](http://arxiv.org/abs/2611.36481v1)
- **Published**: 2026-11-26
- **Categories**: cs.LG

> Combining the Mixture-of-Experts (MoE) paradigm with Low-Rank Adaptation (LoRA) enables parameter-efficient adaptation of large language models (LLMs) to downstream tasks. However, existing LoRA-based MoE approaches often suffer from expert interference and weak specialization, where experts produce...

### Efficient domain-adaptation of Whisper on resource constrained devices
- **Authors**: Dionysios Koulouris, Ilias Maglogiannis
- **arXiv**: [2611.36405](http://arxiv.org/abs/2611.36405v1)
- **Published**: 2026-11-26
- **Categories**: cs.SD, cs.AI

> Mobile speech recognition presents a persistent dilemma: rely on complex and expensive domain-specifically tuned cloud infrastructure or deploy generic on-device models that suf- fer from poor domain adaptation. The evolution of edge devices in terms of computational capabilities opens new avenues t...

### BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving
- **Authors**: Chaokang Jiang, Yucai Bai, Peng Zhou, Frank Zhang
- **arXiv**: [2611.36334](http://arxiv.org/abs/2611.36334v1)
- **Published**: 2026-11-26
- **Categories**: cs.CV, cs.AI

> Closed-loop validation of autonomous driving requires surround-camera video streams that preserve 3D geometric coherence across overlapping views, remain visually stable over multi-minute rollouts, respond faithfully to counterfactual maneuvers, and run at real-time sensor rates. We present BoschDre...

### Investigating the Role of Reasoning Augmentation in Parameter-Efficient Fine-Tuning for Implicit Sentiment Analysis
- **Authors**: Hoang Nguyen Minh, Huy Luu Gia, Dang Van Thin
- **arXiv**: [2611.36255](http://arxiv.org/abs/2611.36255v1)
- **Published**: 2026-11-26
- **Categories**: cs.CL

> Implicit Sentiment Analysis (ISA) demands complex reasoning often absent in standard supervised models. This paper explores the potential of parameter-efficient fine-tuning (PEFT) for ISA using Gemma-7B with Low-Rank Adaptation (LoRA). We introduce a reasoning-aware framework that augments training ...

### SEARS: Semantic Expert Allocation with Retention-guided Synthesis for Multimodal Continual Instruction Tuning
- **Authors**: Huaijie Wang, De Cheng, Jie Li, Nannan Wang, Xinbo Gao
- **arXiv**: [2611.36074](http://arxiv.org/abs/2611.36074v1)
- **Published**: 2026-11-26
- **Categories**: cs.CV

> Real-world vision--language applications require multimodal large language models to continually adapt to new domains and instruction requirements. Multimodal continual instruction tuning must preserve both visual understanding and adherence to earlier instruction-defined task goals and response req...

### GeoDINO: A Unified Geometry-Aware Framework for Multimodal Remote Sensing Semantic Segmentation Across Domains
- **Authors**: Shufan Cheng, Huatao Shang, Liang Yin, Jiaxuan Fang, Zequan Wang, Yitong Liu
- **arXiv**: [2611.36058](http://arxiv.org/abs/2611.36058v1)
- **Published**: 2026-11-26
- **Categories**: cs.CV

> Optical imagery and digital surface models (DSMs) provide complementary appearance and geometric cues for remote sensing semantic segmentation. In practice, pixel-wise labels are costly and cover only a few regions, so segmentation trained on labeled regions has to be accurate both on these regions ...

### Beyond Persona Prompting: Latent-Conditioned Language Models as Psychometrically Valid Synthetic Respondents
- **Authors**: Nicola Milano, Davide Marocco
- **arXiv**: [2611.35882](http://arxiv.org/abs/2611.35882v1)
- **Published**: 2026-11-26
- **Categories**: cs.CL, cs.AI

> Large language models have been proposed as "silicon samples" -- synthetic respondents that stand in for human participants in survey and psychometric research. Existing approaches mostly prompt a model with a persona description and read back answers, which we show reproduces human factor structure...

### Explaining Without Forgetting: Bridging Off-the-Shelf Detectors with a Multimodal LLM for Explainable Deepfake Detection
- **Authors**: Evlampios Apostolidis, Dimitrios Kaltsios, Vasileios Mezaris
- **arXiv**: [2611.35875](http://arxiv.org/abs/2611.35875v1)
- **Published**: 2026-11-26
- **Categories**: cs.CV

> State-of-the-art deepfake detectors can be highly accurate but operate as black boxes, and their decisions are typically explained through saliency maps that show where a detector focuses but not why, leaving the interpretation to human experts. To explain decisions in natural language while retaini...

### Where, What, and How to Forget: A Causal-Geometric Framework for Selective Capability Unlearning
- **Authors**: Akash Das, Ishan Roy
- **arXiv**: [2611.35555](http://arxiv.org/abs/2611.35555v1)
- **Published**: 2026-11-26
- **Categories**: cs.LG, cs.AI

> Capability unlearning in large language models faces a fundamental tension: removing a targeted capability deeply enough to resist recovery while preserving unrelated functionality. Existing methods largely treat unlearning as an optimization problem, modifying broad parameter regions without accoun...

### Knowledge Graph-Guided Temporal Behavior Interpretation with a Local LLM Agent in Smart Homes
- **Authors**: Tianle Hu, Hong Chen, Yenjou Wang
- **arXiv**: [2611.35363](http://arxiv.org/abs/2611.35363v1)
- **Published**: 2026-11-26
- **Categories**: cs.AI

> With the rise in aging populations and single-person households, privacy-preserving smart-home behavior monitoring is increasingly essential for daily living analysis and home-care applications. Smart-home sensors continuously record daily activities; however, these data are typically stored as low-...

### How Are Multi-Adapter LLM Serving Systems Evaluated? An Empirical Study of Baselines, Workloads and Artifacts in 62 Multi-LoRA Serving Papers
- **Authors**: Georgii Kliukovkin
- **arXiv**: [2611.35270](http://arxiv.org/abs/2611.35270v1)
- **Published**: 2026-11-25
- **Categories**: cs.DC, cs.LG

> Low-rank adapters turn one base model into thousands of cheap task- or user-specific variants, and serving those variants concurrently on shared accelerators (multi-LoRA serving) has become its own systems problem. This paper is an empirical study of how the systems proposed for it since 2022 are ev...

### Compact Vision-Language Navigation in Continuous Environmentsvia On-Policy Training and Route-Bearing Output
- **Authors**: Reshad Ul Karim, Syeda Maliha Tabassum, Md. Khalilur Rhaman, Md Rashad Al Hasan Rony
- **arXiv**: [2611.34561](http://arxiv.org/abs/2611.34561v1)
- **Published**: 2026-11-25
- **Categories**: cs.RO, cs.CV

> Instruction-following robots need navigation policies that reach high accuracy and remain inexpensive to train and to run on a single graphics processing unit (GPU). The most accurate vision-language navigation policies for continuous environments rely on language models with 4 to 8 billion paramete...

### Text-Conditioned Low-Rank Adaptation of Time-Series Foundation Models for Multimodal Forecasting
- **Authors**: Kunqi Li, Bin Liang, Zhidong Li
- **arXiv**: [2611.34206](http://arxiv.org/abs/2611.34206v1)
- **Published**: 2026-11-25
- **Categories**: cs.LG

> Time-series foundation models (TSFMs) provide transferable numerical forecasting priors. However, forecast-relevant information may be conveyed in text without being reflected in the observed series. Many multimodal forecasting methods integrate such context through model inputs or intermediate repr...

### geo-eval-harness: An Evaluation Harness for Geospatial Foundation Models
- **Authors**: Nils Lehmann, Caleb Robinson, Isaac Corley, Jennifer Marcus, Inbal Becker-Reshef, Juan M. Lavista Ferres, Hannah Kerner
- **arXiv**: [2611.33990](http://arxiv.org/abs/2611.33990v1)
- **Published**: 2026-11-25
- **Categories**: cs.CV

> Geospatial foundation model (GFM) research papers are plagued by inconsistent evaluation settings (e.g., different pre-processing and probes), making it difficult to separate performance from evaluation choices. We propose geo-eval-harness}, an open-source framework for controlled model comparisons....

### Should Service Requirements Be Scalarized or Constrained When Minimizing Costs? A Case Study on HVAC Control
- **Authors**: Tai-You Chen, Mihael Mohorcic, Blaz Bertalanic, Carolina Fortuna
- **arXiv**: [2611.33946](http://arxiv.org/abs/2611.33946v1)
- **Published**: 2026-11-25
- **Categories**: cs.AI

> Automated decision systems, from learned policies to model-based optimizers, often minimize costs such as energy or resource use while meeting a service requirement, for example the quality of service (QoS) specified in a service level agreement (SLA), a comfort band, or a safety margin. The require...

### Looped Models are Fast Multi-Token Predictors
- **Authors**: Ayhan Suleymanzade, Sean McLeish, Sehoon Kim, Jinwoo Kim, Antoine Bosselut
- **arXiv**: [2611.33896](http://arxiv.org/abs/2611.33896v1)
- **Published**: 2026-11-25
- **Categories**: cs.LG, cs.CL

> Looped language models can adapt computation for predicting a token without a proportional rescaling in unique model parameters by adjusting the number of loops. This property has been used for self-speculative decoding, taking shallow loops as fast drafters and deep loops as verifiers, which is eff...

### Teaching a Multilingual Translation Model Regional Varieties: Castilian and Latin American Spanish, Asturian, Aragonese and Aranese with MADLAD-400-3B-MT
- **Authors**: Nerea de la Torre Veguillas, Pol Gerdt, Raul Quijada, Ivory Dipasupil, Lucía Rado, Francesc Tarrés
- **arXiv**: [2611.33831](http://arxiv.org/abs/2611.33831v1)
- **Published**: 2026-11-25
- **Categories**: cs.CL

> Massively multilingual translation models usually have one tag per language and no control over regional varieties, and they cover a region's smaller languages poorly or not at all. We report three fine-tunes of MADLAD-400-3B-MT, each adding target tags with low-rank adaptation (LoRA), back-translat...

### MESSI: Multi-Expert Soccer Skill Integration for Physics-Based Character Control
- **Authors**: Xiaogang Peng, Jiaqi Zou, Lei Zhong, Sirui Xu, Huaizu Jiang
- **arXiv**: [2611.33011](http://arxiv.org/abs/2611.33011v1)
- **Published**: 2026-11-24
- **Categories**: cs.CV, cs.GR

> Physics-based soccer characters must perform diverse motor skills and transition smoothly between them, such as dribbling into a shot. However, skills that perform well in isolation may fail when executed sequentially, as preceding behaviors can leave the character and ball in unfamiliar states. We ...

### When Repair Accuracy Misleads: Training a VLM on Its Own Failures
- **Authors**: Ang Qi, Yue Wang
- **arXiv**: [2611.32982](http://arxiv.org/abs/2611.32982v1)
- **Published**: 2026-11-24
- **Categories**: cs.CV, cs.CL

> Fine-tuning a vision-language model on its own failures is a direct way to repair it, but accuracy on held-out failures, the obvious measure of success, misleads. Many mined failures are not model errors: a human audit of 100 failures of Qwen3-VL-8B-Instruct on questions generated from COCO and GQA ...

### HazeFlux: Few-Step Generative Priors for Real-World Image Dehazing
- **Authors**: Yunong Liu, Danna Xue, Javier Vazquez-Corral
- **arXiv**: [2611.32632](http://arxiv.org/abs/2611.32632v1)
- **Published**: 2026-11-24
- **Categories**: cs.CV

> Real-world single-image dehazing suffers from severe domain shifts, as paired real data is scarce and models trained on synthetic haze generalize poorly to real-world haze. While pre-trained generative editing models offer powerful image priors to bridge this generalization gap, applying them to ima...

### KiRA: Kronecker Input-Gated Rank Adaptation for Parameter-Efficient Fine-Tuning of Pretrained Models
- **Authors**: Akil Ahmad Taki, Shaikh Anowarul Fattah
- **arXiv**: [2611.33236](http://arxiv.org/abs/2611.33236v1)
- **Published**: 2026-11-24
- **Categories**: cs.LG, cs.AI

> Full fine-tuning of large pretrained models is expensive, and parameter-efficient fine-tuning (PEFT) is the standard alternative. Most PEFT methods use low-rank updates, whose rank lies far below that of full fine-tuning and is the same for every input. Input-adaptive variants vary the capacity per ...

### Improving Character Identity Consistency in Diffusion-Based Visual Story Generation through Identity Memory and Automatic Reranking
- **Authors**: Maria-Emilia Grigore, Stelian Spînu
- **arXiv**: [2611.32383](http://arxiv.org/abs/2611.32383v1)
- **Published**: 2026-11-24
- **Categories**: cs.CV

> Automatic visual story generation using diffusion-based models has become an increasingly important research direction in generative artificial intelligence. However, maintaining character identity consistency across consecutive frames remains an open challenge, as existing models often produce sign...

### Reproducing the Speech Labels of Qwen3-Omni's Talker: Mimi in bf16, and a Last-Frame Pitfall
- **Authors**: Yuxuan Chen
- **arXiv**: [2611.32286](http://arxiv.org/abs/2611.32286v1)
- **Published**: 2026-11-24
- **Categories**: cs.SD, cs.AI, eess.AS

> Qwen3-Omni speaks through a Talker predicting 16 codebooks of a 12.5 Hz audio codec, but the encoder that made its training labels was not released, so new voices cannot be trained on matching labels. We identify this encoder from the released model's behavior. White-box regression shows that the co...

### Doc-to-LoRA Analysis: Query Conditioning, Wrong Facts, and Distractor Interference
- **Authors**: Jesper Derehag
- **arXiv**: [2611.30825](http://arxiv.org/abs/2611.30825v1)
- **Published**: 2026-11-23
- **Categories**: cs.LG

> Doc-to-LoRA (D2L) compiles documents into low-rank adapters, allowing language models to use their contents without repeatedly processing the original text. We investigate its suitability for internalizing user memories through factual question answering, controlled interventions, and a production M...

---

## Suggested papers.json entries (DRAFT — review before merging)

```json
[
  {
    "id": "li-2026",
    "title": "PerLIC: Learned Lossless Compression with Small Integer CPU Decoders",
    "authors": [
      "Daxin Li",
      "Kai Wang",
      "Yuanchao Bai",
      "Yujia Chen",
      "Wenbo Zhao",
      "Junjun Jiang",
      "Xianming Liu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.37389",
    "paper_url": "https://arxiv.org/abs/2611.37389",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "nepal-2026",
    "title": "Adaptable multimodal Key Information Extraction from Screenshots: Combining Vision and Language Information",
    "authors": [
      "Arjun Nepal",
      "Tobias Bocklet"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.37351",
    "paper_url": "https://arxiv.org/abs/2611.37351",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "chen-2026",
    "title": "FedRCA: Rank-Conjugate Adaptation for Heterogeneous-Rank Federated LoRA",
    "authors": [
      "Yiming Chen",
      "Zheng Jiang",
      "Lifeng Sun"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.37101",
    "paper_url": "https://arxiv.org/abs/2611.37101",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "cao-2026",
    "title": "Pub2FedIE: Public biomedical adapter preparation for efficient federated clinical information extraction with large language models",
    "authors": [
      "Tianle Cao",
      "Anran Li",
      "Hua Xu",
      "Qingyu Chen"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.37057",
    "paper_url": "https://arxiv.org/abs/2611.37057",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "qiao-2026",
    "title": "Collaboration through Diversity and Specialization via Orthogonality for Improved LoRA-based MoE",
    "authors": [
      "Fuli Qiao",
      "Mehrdad Mahdavi"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.36481",
    "paper_url": "https://arxiv.org/abs/2611.36481",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "koulouris-2026",
    "title": "Efficient domain-adaptation of Whisper on resource constrained devices",
    "authors": [
      "Dionysios Koulouris",
      "Ilias Maglogiannis"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.36405",
    "paper_url": "https://arxiv.org/abs/2611.36405",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "jiang-2026",
    "title": "BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving",
    "authors": [
      "Chaokang Jiang",
      "Yucai Bai",
      "Peng Zhou",
      "Frank Zhang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.36334",
    "paper_url": "https://arxiv.org/abs/2611.36334",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "minh-2026",
    "title": "Investigating the Role of Reasoning Augmentation in Parameter-Efficient Fine-Tuning for Implicit Sentiment Analysis",
    "authors": [
      "Hoang Nguyen Minh",
      "Huy Luu Gia",
      "Dang Van Thin"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.36255",
    "paper_url": "https://arxiv.org/abs/2611.36255",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "wang-2026",
    "title": "SEARS: Semantic Expert Allocation with Retention-guided Synthesis for Multimodal Continual Instruction Tuning",
    "authors": [
      "Huaijie Wang",
      "De Cheng",
      "Jie Li",
      "Nannan Wang",
      "Xinbo Gao"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.36074",
    "paper_url": "https://arxiv.org/abs/2611.36074",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "cheng-2026",
    "title": "GeoDINO: A Unified Geometry-Aware Framework for Multimodal Remote Sensing Semantic Segmentation Across Domains",
    "authors": [
      "Shufan Cheng",
      "Huatao Shang",
      "Liang Yin",
      "Jiaxuan Fang",
      "Zequan Wang",
      "Yitong Liu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.36058",
    "paper_url": "https://arxiv.org/abs/2611.36058",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "milano-2026",
    "title": "Beyond Persona Prompting: Latent-Conditioned Language Models as Psychometrically Valid Synthetic Respondents",
    "authors": [
      "Nicola Milano",
      "Davide Marocco"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.35882",
    "paper_url": "https://arxiv.org/abs/2611.35882",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "apostolidis-2026",
    "title": "Explaining Without Forgetting: Bridging Off-the-Shelf Detectors with a Multimodal LLM for Explainable Deepfake Detection",
    "authors": [
      "Evlampios Apostolidis",
      "Dimitrios Kaltsios",
      "Vasileios Mezaris"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.35875",
    "paper_url": "https://arxiv.org/abs/2611.35875",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "das-2026",
    "title": "Where, What, and How to Forget: A Causal-Geometric Framework for Selective Capability Unlearning",
    "authors": [
      "Akash Das",
      "Ishan Roy"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.35555",
    "paper_url": "https://arxiv.org/abs/2611.35555",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "hu-2026",
    "title": "Knowledge Graph-Guided Temporal Behavior Interpretation with a Local LLM Agent in Smart Homes",
    "authors": [
      "Tianle Hu",
      "Hong Chen",
      "Yenjou Wang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.35363",
    "paper_url": "https://arxiv.org/abs/2611.35363",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "kliukovkin-2026",
    "title": "How Are Multi-Adapter LLM Serving Systems Evaluated? An Empirical Study of Baselines, Workloads and Artifacts in 62 Multi-LoRA Serving Papers",
    "authors": [
      "Georgii Kliukovkin"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.35270",
    "paper_url": "https://arxiv.org/abs/2611.35270",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "karim-2026",
    "title": "Compact Vision-Language Navigation in Continuous Environmentsvia On-Policy Training and Route-Bearing Output",
    "authors": [
      "Reshad Ul Karim",
      "Syeda Maliha Tabassum",
      "Md. Khalilur Rhaman",
      "Md Rashad Al Hasan Rony"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.34561",
    "paper_url": "https://arxiv.org/abs/2611.34561",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "li-2026",
    "title": "Text-Conditioned Low-Rank Adaptation of Time-Series Foundation Models for Multimodal Forecasting",
    "authors": [
      "Kunqi Li",
      "Bin Liang",
      "Zhidong Li"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.34206",
    "paper_url": "https://arxiv.org/abs/2611.34206",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "lehmann-2026",
    "title": "geo-eval-harness: An Evaluation Harness for Geospatial Foundation Models",
    "authors": [
      "Nils Lehmann",
      "Caleb Robinson",
      "Isaac Corley",
      "Jennifer Marcus",
      "Inbal Becker-Reshef",
      "Juan M. Lavista Ferres",
      "Hannah Kerner"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.33990",
    "paper_url": "https://arxiv.org/abs/2611.33990",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "chen-2026",
    "title": "Should Service Requirements Be Scalarized or Constrained When Minimizing Costs? A Case Study on HVAC Control",
    "authors": [
      "Tai-You Chen",
      "Mihael Mohorcic",
      "Blaz Bertalanic",
      "Carolina Fortuna"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.33946",
    "paper_url": "https://arxiv.org/abs/2611.33946",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "suleymanzade-2026",
    "title": "Looped Models are Fast Multi-Token Predictors",
    "authors": [
      "Ayhan Suleymanzade",
      "Sean McLeish",
      "Sehoon Kim",
      "Jinwoo Kim",
      "Antoine Bosselut"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.33896",
    "paper_url": "https://arxiv.org/abs/2611.33896",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "veguillas-2026",
    "title": "Teaching a Multilingual Translation Model Regional Varieties: Castilian and Latin American Spanish, Asturian, Aragonese and Aranese with MADLAD-400-3B-MT",
    "authors": [
      "Nerea de la Torre Veguillas",
      "Pol Gerdt",
      "Raul Quijada",
      "Ivory Dipasupil",
      "Lucía Rado",
      "Francesc Tarrés"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.33831",
    "paper_url": "https://arxiv.org/abs/2611.33831",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "peng-2026",
    "title": "MESSI: Multi-Expert Soccer Skill Integration for Physics-Based Character Control",
    "authors": [
      "Xiaogang Peng",
      "Jiaqi Zou",
      "Lei Zhong",
      "Sirui Xu",
      "Huaizu Jiang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.33011",
    "paper_url": "https://arxiv.org/abs/2611.33011",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "qi-2026",
    "title": "When Repair Accuracy Misleads: Training a VLM on Its Own Failures",
    "authors": [
      "Ang Qi",
      "Yue Wang"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.32982",
    "paper_url": "https://arxiv.org/abs/2611.32982",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "liu-2026",
    "title": "HazeFlux: Few-Step Generative Priors for Real-World Image Dehazing",
    "authors": [
      "Yunong Liu",
      "Danna Xue",
      "Javier Vazquez-Corral"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.32632",
    "paper_url": "https://arxiv.org/abs/2611.32632",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "taki-2026",
    "title": "KiRA: Kronecker Input-Gated Rank Adaptation for Parameter-Efficient Fine-Tuning of Pretrained Models",
    "authors": [
      "Akil Ahmad Taki",
      "Shaikh Anowarul Fattah"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.33236",
    "paper_url": "https://arxiv.org/abs/2611.33236",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "grigore-2026",
    "title": "Improving Character Identity Consistency in Diffusion-Based Visual Story Generation through Identity Memory and Automatic Reranking",
    "authors": [
      "Maria-Emilia Grigore",
      "Stelian Spînu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.32383",
    "paper_url": "https://arxiv.org/abs/2611.32383",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "chen-2026",
    "title": "Reproducing the Speech Labels of Qwen3-Omni's Talker: Mimi in bf16, and a Last-Frame Pitfall",
    "authors": [
      "Yuxuan Chen"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.32286",
    "paper_url": "https://arxiv.org/abs/2611.32286",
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
    "added_date": "2026-11-30"
  },
  {
    "id": "derehag-2026",
    "title": "Doc-to-LoRA Analysis: Query Conditioning, Wrong Facts, and Distractor Interference",
    "authors": [
      "Jesper Derehag"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2611.30825",
    "paper_url": "https://arxiv.org/abs/2611.30825",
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
    "added_date": "2026-11-30"
  }
]
```
