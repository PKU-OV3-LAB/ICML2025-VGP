---
language:
- en
tags:
- arxiv:2505.04121
- vision-gnn
- graph-neural-networks
- visual-prompting
- parameter-efficient-fine-tuning
library_name: pytorch
---

# Vision Graph Prompting via Semantic Low-Rank Decomposition

How can a frozen vision GNN adapt when both graph topology and patch features carry semantics? VGP introduces SeLo-Graph, SeLo-Edge and SeLo-Node prompts. Virtual nodes capture longer-range interactions, while low-rank components modulate messages and features on the existing graph.

[ICML 2025 paper](https://proceedings.mlr.press/v267/ai25b.html) · [arXiv](https://arxiv.org/abs/2505.04121) · [Project](https://pku-ov3-lab.github.io/ICML2025-VGP/) · [Code](https://github.com/PKU-OV3-LAB/ICML2025-VGP)

## Model and weight availability

No task-tuned VGP vision checkpoint is linked in the release. [Pyramid ViG-M](https://github.com/huawei-noah/Efficient-AI-Backbones/releases/download/pyramid-vig/pvig_m_im21k_90e.pth) is an upstream initialization; [GIN pretraining archives](https://github.com/zhoujiahuan1991/ICML2025-VGP/releases/tag/pre-trained-weights) serve the separate graph experiments.

This card documents the implementation and its release status. No model binary is hosted in this card repository.

## Intended use and evaluation

Table 1 · Pyramid ViG-M; top-1 accuracy (%), reported mean across ten datasets. Selected datasets below; the mean is not the mean of the displayed columns.

| Method | CUB-200 | CIFAR-100 | SVHN | Ten-set mean |
| --- | --- | --- | --- | --- |
| Full Fine-Tuning | 89.0 | 89.2 | 91.7 | 89.0 |
| VGP (Ours) | 87.4 | 89.7 | 96.9 | 89.6 |

Image classification on Pyramid ViG-M and non-visual graph tasks on a GIN were evaluated separately. ViT-B rows are reference results for a different backbone.

## Reproduction

[Quick start and configuration](https://github.com/PKU-OV3-LAB/ICML2025-VGP#quick-start) · [Machine-readable results](https://github.com/PKU-OV3-LAB/ICML2025-VGP/blob/main/docs/data/results.json)

## Citation

```bibtex
@InProceedings{pmlr-v267-ai25b,
  title = {Vision Graph Prompting via Semantic Low-Rank Decomposition},
  author = {Ai, Zixiang and Liu, Zichen and Zhou, Jiahuan},
  booktitle = {Proceedings of the 42nd International Conference on Machine Learning},
  pages = {809--821},
  year = {2025},
  editor = {Singh, Aarti and Fazel, Maryam and Hsu, Daniel and Lacoste-Julien, Simon and Berkenkamp, Felix and Maharaj, Tegan and Wagstaff, Kiri and Zhu, Jerry},
  volume = {267},
  series = {Proceedings of Machine Learning Research},
  month = {13--19 Jul},
  publisher = {PMLR},
  pdf = {https://raw.githubusercontent.com/mlresearch/v267/main/assets/ai25b/ai25b.pdf},
  url = {https://proceedings.mlr.press/v267/ai25b.html}
}
```
