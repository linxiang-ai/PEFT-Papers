# New arXiv PEFT papers — 2026-12-28

_Window: last 7 days. Queries:_
- `parameter-efficient fine-tuning`
- `LoRA fine-tuning`
- `adapter tuning`
- `prompt tuning large language model`
- `low-rank adaptation`

Total new (deduped against papers.json): **15**.

## Candidates

### ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution
- **Authors**: Alessio Spagnoletti, Yanhao Li, Pablo Arias, Gabriele Facciolo, Marcelo Pereyra, Andrés Almansa
- **arXiv**: [2612.41152](http://arxiv.org/abs/2612.41152v1)
- **Published**: 2026-12-24
- **Categories**: cs.CV

> Videos recorded at a low frame rate with long exposures are often motion-blurred, temporally aliased and of poor spatial resolution. Recovering a sharp video from such observations is severely ill-posed: it requires jointly deblurring and super-resolving them to a higher frame rate and pixel resolut...

### Are Images Necessary for Visual Safety Alignment?
- **Authors**: Langqi Yang, Tianhang Zheng, Yuhan Li, Kedong Xiu, Mengnan Zhao, Youbang Sun, Qiaosheng Zhang, Chaochao Lu, Zhan Qin, Kui Ren
- **arXiv**: [2612.40825](http://arxiv.org/abs/2612.40825v1)
- **Published**: 2026-12-24
- **Categories**: cs.AI

> Visual safety alignment for vision-language models (VLMs) typically relies on safety training images. Text-only training, by contrast, is widely assumed to transfer poorly to visual inputs without extra mechanisms to bridge the modality gap between vision and text. Here we present two findings that ...

### DECANT What You Distill: Trait-Agnostic Removal of Subliminal Traits via Drift-Guided Adapter Pruning
- **Authors**: Kingshuk Gupta, Varun Gumma, Navonil Majumder, Soujanya Poria
- **arXiv**: [2612.40394](http://arxiv.org/abs/2612.40394v1)
- **Published**: 2026-12-24
- **Categories**: cs.AI

> Subliminal learning allows language models to inherit unwanted traits through semantically unrelated training data, rendering data-level defenses ineffective. However, suppressing these traits in a student's outputs need not remove the learning associated with their transfer. To address this, we pro...

### Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning
- **Authors**: Eran Nahum, Alaa Maalouf
- **arXiv**: [2612.39602](http://arxiv.org/abs/2612.39602v1)
- **Published**: 2026-12-23
- **Categories**: cs.LG, cs.CL

> Fine-tuning teaches a language model new skills, but often at the cost of forgetting old ones. Existing approaches to reduce forgetting also come at a cost: low-rank adaptation and small learning rates can limit learning, while self-distillation fine-tuning (SDFT) reportedly requires about 2.5 times...

### With Secret Steps, Thou Walkest: Privacy-Aware Continual Gait Recognition with Task-Specific Modulation and Wavelet Replay
- **Authors**: Mattia Tamiazzo, Tommaso Danieli, Simone Milani
- **arXiv**: [2612.39364](http://arxiv.org/abs/2612.39364v2)
- **Published**: 2026-12-23
- **Categories**: cs.CR, cs.AI, cs.LG

> Continual learning allows biometric identification systems to enroll new subjects without full retraining, but sequential fine-tuning causes catastrophic forgetting. Moreover, the shared parameters that retain old knowledge also expose information about the training samples to membership inference a...

### Right Paper, Wrong Answer: Evidence Use and Computational Intelligence in Scientific Question Answering
- **Authors**: Vanessander De Matos Muinge, Ufuk Tanrıverdi, Maula Ahmad Syakur
- **arXiv**: [2612.38531](http://arxiv.org/abs/2612.38531v1)
- **Published**: 2026-12-23
- **Categories**: cs.CL, cs.AI, cs.IR

> Retrieval-augmented systems often find the right scientific paper and still answer wrongly. The IEEE CIS Technical Challenge requires every team to use the same model, Olmo-3.1-32B-Instruct. In our entry, the needed fact was already in the prompt for most wrong answers, so we treated the task as a p...

### One Image, Parallel Decisions: Structured Querying for Zero-Shot Multi-Label Recognition
- **Authors**: Xiaowen Yan, Xiaohui Zhong, Jiangnan Li, Kangrui Ren, Linqing Huang, Min Gan, Jinfu Fan
- **arXiv**: [2612.38425](http://arxiv.org/abs/2612.38425v1)
- **Published**: 2026-12-23
- **Categories**: cs.CV

> Generative multimodal large language models (MLLMs) combine visual understanding with language-conditioned reasoning, offering considerable potential for zero-shot multi-label recognition. However, their generative interface does not naturally provide scores for multiple non-exclusive categories: la...

### STODA: Structured Tiling via Orthogonal Design Adapters
- **Authors**: Harshavardhan Adepu, Vikas Singh
- **arXiv**: [2612.37934](http://arxiv.org/abs/2612.37934v1)
- **Published**: 2026-12-22
- **Categories**: cs.LG, cs.AI

> Modern foundation models increasingly rely on functional decomposition, representing complex mappings as mixtures of simpler primitives. Sparse Mixture-of-Experts (MoE) architectures provide an efficient realization of this principle, but often suffer from expert collapse. Existing load-balancing he...

### Do Foundation Encoders Reduce Annotation Needed for Organelle Segmentation in Volume EM?
- **Authors**: Zewen Zhuo, Alejandra Sierra, Jussi Tohka
- **arXiv**: [2612.37928](http://arxiv.org/abs/2612.37928v1)
- **Published**: 2026-12-22
- **Categories**: cs.CV

> Volume electron microscopy (vEM) resolves organelles across whole cells but requires extensive slice-level segmentation. Although foundation encoders may reduce annotation requirements, previous EM studies focused mainly on mitochondria, used either full annotations or untrained models with sparse p...

### GUST: Graph-Guided Continual Adaptation of Weather and Climate Foundation Models
- **Authors**: Qisheng Xu, Liyuan Wang, Kanglei Zhou, Ming Feng, Yutao Dou, Huaimin Wang, Kele Xu
- **arXiv**: [2612.36999](http://arxiv.org/abs/2612.36999v1)
- **Published**: 2026-12-22
- **Categories**: cs.LG, cs.AI

> Weather and climate foundation models must accommodate evolving prediction needs, yet existing adaptation typically assumes a static lifecycle in which each task is learned independently from the same pretrained checkpoint. We systematically investigate continual learning (CL) under sequential acces...

### Machine Unlearning via Decomposable LoRA Adaptation for Brain MRI Segmentation
- **Authors**: Adhitya Kamakshidasan, Tyler Richards, Tolga Tasdizen
- **arXiv**: [2612.36013](http://arxiv.org/abs/2612.36013v1)
- **Published**: 2026-12-21
- **Categories**: cs.CV

> A patient may initially share data for medical AI research but may later withdraw consent. By then, the data may have already shaped an AI model that took substantial time and computing resources to train. We investigate how to remove the contributions of such patients without retraining the model o...

### What the Weights Say and What the Model Knows
- **Authors**: Roy Abel, Shimon Ullman
- **arXiv**: [2612.35664](http://arxiv.org/abs/2612.35664v1)
- **Published**: 2026-12-21
- **Categories**: cs.CL, cs.AI

> A hypernetwork can compile a document into a low-rank adapter on a frozen language model. We measure what that adapter stores, in the weights and in the answers, on the same controlled documents. Cosine similarity in the adapter ranks a one-fact edit as closer to the original than a paraphrase of th...

### BalPRM: Balanced Multi-Domain Adaptation of Process Reward Models
- **Authors**: Eunkyeong Lee, Mihyeon Kim, Ji-Eun Han, Minho Lee
- **arXiv**: [2612.34913](http://arxiv.org/abs/2612.34913v1)
- **Published**: 2026-12-21
- **Categories**: cs.CL, cs.AI, cs.LG, cs.SE

> A mathematical process reward model (PRM) can rank a correct line of code above a faulty alternative yet struggle to locate the first error in a program. How does adaptation change these abilities when mathematical supervision far outweighs data from new domains? We study tool-assisted scientific re...

### Tracked Site Adaptation of a Time-Series Foundation Model for Short-Term Forecasting of AI Data Center Training Loads
- **Authors**: Muhammad Haseeb Arshad
- **arXiv**: [2612.34027](http://arxiv.org/abs/2612.34027v1)
- **Published**: 2026-12-21
- **Categories**: eess.SY, cs.LG

> The power of an artificial intelligence (AI) training job switches between two levels within seconds, so on-site generation and storage need a forecast of the next minute. Forecasters trained on site data cannot serve a new site, and a pretrained time-series foundation model does not improve as the ...

### Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B
- **Authors**: Li Wan, Wentao Lu, Jesse Clark
- **arXiv**: [2612.33910](http://arxiv.org/abs/2612.33910v1)
- **Published**: 2026-12-21
- **Categories**: cs.LG

> Speculative decoding speeds up a large language model (LLM) by letting a drafter propose several tokens that the model then verifies in one pass. Uno trains low-rank adapters (LoRA) so that the model drafts its own future tokens without a separate drafter, and it was demonstrated on a dense 8B model...

---

## Suggested papers.json entries (DRAFT — review before merging)

```json
[
  {
    "id": "spagnoletti-2026",
    "title": "ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution",
    "authors": [
      "Alessio Spagnoletti",
      "Yanhao Li",
      "Pablo Arias",
      "Gabriele Facciolo",
      "Marcelo Pereyra",
      "Andrés Almansa"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.41152",
    "paper_url": "https://arxiv.org/abs/2612.41152",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "yang-2026",
    "title": "Are Images Necessary for Visual Safety Alignment?",
    "authors": [
      "Langqi Yang",
      "Tianhang Zheng",
      "Yuhan Li",
      "Kedong Xiu",
      "Mengnan Zhao",
      "Youbang Sun",
      "Qiaosheng Zhang",
      "Chaochao Lu",
      "Zhan Qin",
      "Kui Ren"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.40825",
    "paper_url": "https://arxiv.org/abs/2612.40825",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "gupta-2026",
    "title": "DECANT What You Distill: Trait-Agnostic Removal of Subliminal Traits via Drift-Guided Adapter Pruning",
    "authors": [
      "Kingshuk Gupta",
      "Varun Gumma",
      "Navonil Majumder",
      "Soujanya Poria"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.40394",
    "paper_url": "https://arxiv.org/abs/2612.40394",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "nahum-2026",
    "title": "Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning",
    "authors": [
      "Eran Nahum",
      "Alaa Maalouf"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.39602",
    "paper_url": "https://arxiv.org/abs/2612.39602",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "tamiazzo-2026",
    "title": "With Secret Steps, Thou Walkest: Privacy-Aware Continual Gait Recognition with Task-Specific Modulation and Wavelet Replay",
    "authors": [
      "Mattia Tamiazzo",
      "Tommaso Danieli",
      "Simone Milani"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.39364",
    "paper_url": "https://arxiv.org/abs/2612.39364",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "muinge-2026",
    "title": "Right Paper, Wrong Answer: Evidence Use and Computational Intelligence in Scientific Question Answering",
    "authors": [
      "Vanessander De Matos Muinge",
      "Ufuk Tanrıverdi",
      "Maula Ahmad Syakur"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.38531",
    "paper_url": "https://arxiv.org/abs/2612.38531",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "yan-2026",
    "title": "One Image, Parallel Decisions: Structured Querying for Zero-Shot Multi-Label Recognition",
    "authors": [
      "Xiaowen Yan",
      "Xiaohui Zhong",
      "Jiangnan Li",
      "Kangrui Ren",
      "Linqing Huang",
      "Min Gan",
      "Jinfu Fan"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.38425",
    "paper_url": "https://arxiv.org/abs/2612.38425",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "adepu-2026",
    "title": "STODA: Structured Tiling via Orthogonal Design Adapters",
    "authors": [
      "Harshavardhan Adepu",
      "Vikas Singh"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.37934",
    "paper_url": "https://arxiv.org/abs/2612.37934",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "zhuo-2026",
    "title": "Do Foundation Encoders Reduce Annotation Needed for Organelle Segmentation in Volume EM?",
    "authors": [
      "Zewen Zhuo",
      "Alejandra Sierra",
      "Jussi Tohka"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.37928",
    "paper_url": "https://arxiv.org/abs/2612.37928",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "xu-2026",
    "title": "GUST: Graph-Guided Continual Adaptation of Weather and Climate Foundation Models",
    "authors": [
      "Qisheng Xu",
      "Liyuan Wang",
      "Kanglei Zhou",
      "Ming Feng",
      "Yutao Dou",
      "Huaimin Wang",
      "Kele Xu"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.36999",
    "paper_url": "https://arxiv.org/abs/2612.36999",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "kamakshidasan-2026",
    "title": "Machine Unlearning via Decomposable LoRA Adaptation for Brain MRI Segmentation",
    "authors": [
      "Adhitya Kamakshidasan",
      "Tyler Richards",
      "Tolga Tasdizen"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.36013",
    "paper_url": "https://arxiv.org/abs/2612.36013",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "abel-2026",
    "title": "What the Weights Say and What the Model Knows",
    "authors": [
      "Roy Abel",
      "Shimon Ullman"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.35664",
    "paper_url": "https://arxiv.org/abs/2612.35664",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "lee-2026",
    "title": "BalPRM: Balanced Multi-Domain Adaptation of Process Reward Models",
    "authors": [
      "Eunkyeong Lee",
      "Mihyeon Kim",
      "Ji-Eun Han",
      "Minho Lee"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.34913",
    "paper_url": "https://arxiv.org/abs/2612.34913",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "arshad-2026",
    "title": "Tracked Site Adaptation of a Time-Series Foundation Model for Short-Term Forecasting of AI Data Center Training Loads",
    "authors": [
      "Muhammad Haseeb Arshad"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.34027",
    "paper_url": "https://arxiv.org/abs/2612.34027",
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
    "added_date": "2026-12-28"
  },
  {
    "id": "wan-2026",
    "title": "Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B",
    "authors": [
      "Li Wan",
      "Wentao Lu",
      "Jesse Clark"
    ],
    "venue": "arXiv",
    "year": 2026,
    "arxiv": "2612.33910",
    "paper_url": "https://arxiv.org/abs/2612.33910",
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
    "added_date": "2026-12-28"
  }
]
```
