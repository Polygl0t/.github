<div align="center">
  <img src="./polyglot-banner.png" alt="Polyglot: foundation models for low- and mid-resource languages" width="100%">
</div>

## Overview

Polyglot is an initiative to close the linguistic divide in NLP by developing efficient and accessible open-source foundation models for all languages. Most language technology is still built for English first, and we address this imbalance by creating tools, models, and datasets that support open, sustainable, and inclusive AI development.

* The codebase used for the developemnt of our models and datasets is the foundry: <https://github.com/Polygl0t/llm-foundry>
* All evaluations we run are integrated into our fork of the EleutherAI/lm-evaluation-harness fork: <https://github.com/Polygl0t/lm-evaluation-harness>
* All our releases are available on Hugging Face: <https://huggingface.co/Polygl0t>

## Recent Publications 📚

* **Tucano Trem3ndous: Even Better Open Source LLMs for Portuguese** | [Base](https://huggingface.co/collections/Polygl0t/tucano-3-base) | [Instruct](https://huggingface.co/collections/Polygl0t/tucano-3-instruct) | [Think](https://huggingface.co/collections/Polygl0t/tucano-3-think) | [Blog](https://huggingface.co/blog/Polygl0t/tucano3) |
* **EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents** | [GitHub](https://github.com/Polygl0t/EvidenceQuest) | [Collection](https://huggingface.co/collections/Polygl0t/evidencequest) | [Paper](https://arxiv.org/abs/2612.16826) |
* **Tucano 2 Cool: Better Open Source LLMs for Portuguese** | [GitHub](https://github.com/Polygl0t/llm-foundry) | [Collection](https://huggingface.co/collections/Polygl0t/tucano2) | [Paper](https://arxiv.org/abs/2603.03543) |
* **Raising Bars, Not Parameters: LilMoo Compact Language Model for Hindi** | [GitHub](https://github.com/Polygl0t/llm-foundry) | [Collection](https://huggingface.co/collections/Polygl0t/lilmoo) | [Paper](https://arxiv.org/abs/2603.03508) |
* **LilTii: A 0.6B Bengali Language Model that Outperforms Qwen** | [GitHub](https://github.com/Polygl0t/llm-foundry) | [Collection](https://huggingface.co/collections/Polygl0t/liltii) | [Blog](https://huggingface.co/blog/Polygl0t/liltii) |
* **ViTucano: A Portuguese Vision Assistant** | [GitHub](https://github.com/Nkluge-correa/TinyLLaVA_Factory) | [Collection](https://huggingface.co/collections/TucanoBR/vitucano-v1-67804623a92cd2fabcafa0a3) |
* **Tucano: Advancing Neural Text Generation for Portuguese** | [GitHub](https://github.com/Nkluge-correa/Tucano) | [Collection](https://huggingface.co/collections/TucanoBR/tucano-670565e8c5325fb7f2da4361) | [Paper](https://www.sciencedirect.com/science/article/pii/S2666389925001734) |
* **TeenyTinyLlama: open-source tiny language models trained in Brazilian Portuguese** | [GitHub](https://github.com/Nkluge-correa/TeenyTinyLlama) | [Collection](https://huggingface.co/collections/nicholasKluge/teenytinyllama-6582ea8129e72d1ea4d384f1) | [Paper](https://www.sciencedirect.com/science/article/pii/S2666827024000343) |

## News 🚀

* [17/12/2026] We release [GigaWort](https://huggingface.co/datasets/Polygl0t/gigawort-v1), a 1-trillion-token German corpus with document-level quality annotations, and [Pilea-0.6B-Base](https://huggingface.co/Polygl0t/Pilea-0.6B-Base), a German language model, trained from scratch on ~998B tokens of German, English, maths and code! 🇩🇪 
* [16/12/2026] We release [Tucano Trem3ndous](https://huggingface.co/blog/Polygl0t/tucano3), the third generation of the Tucano family, and some of the finest work we have done for Portuguese so far. 🦜
* [11/12/2026] We release [EvidenceQuest 🧭](https://huggingface.co/collections/Polygl0t/evidencequest), A Portuguese (pt-BR) benchmark of web-agent tasks, built by weaving verifiable evidence chains, graded without an LLM judge, and replayable offline from a frozen snapshot.
* [05/03/2026] Tucano2, LilMoo, and LilTii are released! 🦜 🐮 🐯
* [24/07/2025] Peer-reviewed article "[Tucano: Advancing Neural Text Generation for Portuguese](https://doi.org/10.1016/j.patter.2025.101325)" is published in Patterns, with all models and datasets released on [Hugging Face](https://huggingface.co/TucanoBR).
* [13/01/2025] We release ViTucano, a pair of vision assistants natively pretrained in Portuguese ([ViTucano-1b5-v1](https://huggingface.co/TucanoBR/ViTucano-1b5-v1), [ViTucano-2b8-v1](https://huggingface.co/TucanoBR/ViTucano-2b8-v1)).
* [13/01/2025] We release the datasets used to pretrain and fine-tune the ViTucano models: [ViTucano-Pretrain](https://huggingface.co/datasets/TucanoBR/ViTucano-Pretrain) and [ViTucano-SFT](https://huggingface.co/datasets/TucanoBR/ViTucano-SFT).
* [29/11/2024] Tucano is mentioned on Deutsche Welle: "[Cientistas criam maior banco de dados em português para IA](https://www.dw.com/pt-br/pesquisadores-da-alemanha-criam-maior-banco-de-dados-p%C3%BAblico-em-portugu%C3%AAs-para-ia/a-70917082)".
* [27/11/2024] Tucano video presentation at the C4AI (USP) [available on [YouTube](https://www.youtube.com/watch?v=BscOHn54ld8)].
* [12/11/2024] "[Tucano: Advancing Neural Text Generation for Portuguese](https://arxiv.org/abs/2411.07854)" is published as a preprint on ArXiv, with all models and datasets released on [Hugging Face](https://huggingface.co/TucanoBR).

## Acknowledgments

Polyglot is a project funded by:

* The German Federal Ministry of Education and Research (BMBF) and the Ministry of Culture and Science of the State of North Rhine-Westphalia (MWK) as part of TRA Sustainable Futures (University of Bonn) and the Excellence Strategy of the federal and state governments.
* The German Federal Ministry of Research, Technology and Space (BMFTR) through the AI Methods Verbundprojekt SciLiTERA.
* The State of North Rhine-Westphalia, through the Lamarr Institute for Machine Learning and Artificial Intelligence.

We also gratefully acknowledge access to the Marvin and Bender clusters, hosted by the University of Bonn and maintained by the university’s High Performance Computing Team. We also appreciate the support team that maintains the Bonn Analysis Facility (BAF) for its constant support and maintenance of the infrastructure we all share.

In addition to these local computing resources, we gratefully acknowledge the Gauss Centre for Supercomputing e.V. (www.gauss-centre.eu) for funding this project by providing computing time on the GCS Supercomputer JUPITER Booster at the Jülich Supercomputing Centre.
