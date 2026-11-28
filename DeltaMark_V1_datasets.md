# DeltaMark Public Datasets and Citation Links

Companion materials for *Multi-Scale Residual Generation for High-Fidelity Short-Text Invisible Image Watermarking*.

This study uses two publicly available image datasets.

## CrowdHuman / CH15k

- Dataset homepage: [CrowdHuman](https://www.crowdhuman.org/)
- Paper: [CrowdHuman: A Benchmark for Detecting Human in a Crowd](https://arxiv.org/abs/1805.00123)
- Overview: CrowdHuman is a public benchmark for detecting people in dense crowds. It provides full-body, visible-region, and head annotations and supports pedestrian detection, occlusion analysis, and cross-dataset evaluation.
- Use in this study: CH15k is a collection of 15,000 images drawn from CrowdHuman. Of these, 12,000 were used for training and 3,000 for validation. The filenames, file sizes in bytes, and SHA-256 hashes have been verified.
- Data sharing: Obtain the images under the original CrowdHuman license and terms of use. This page provides neither an image archive nor permission to redistribute the images.

```bibtex
@article{shao2018crowdhuman,
  title={CrowdHuman: A Benchmark for Detecting Human in a Crowd},
  author={Shao, Shuai and Zhao, Zijian and Li, Boxun and Xiao, Tete and Yu, Gang and Zhang, Xiangyu and Sun, Jian},
  journal={arXiv preprint arXiv:1805.00123},
  year={2018}
}
```

## MIRFLICKR-25000

- Dataset homepage (legacy site, may time out): [MIRFLICKR](https://press.liacs.nl/mirflickr/)
- Paper (for reference if the dataset site is unavailable): [The MIR Flickr Retrieval Evaluation](https://doi.org/10.1145/1460096.1460104)
- Overview: MIRFLICKR-25000 contains 25,000 Flickr images and is a public benchmark for cross-modal retrieval and image content evaluation.
- Use in this study: A subset of 994 images was used to evaluate cross-dataset generalization. This subset was not used to train DeltaMark.
- Data sharing: This package includes the [994-image subset manifest](../manifests/covers_mirflickr_994.jsonl). The original images must be obtained under the upstream terms.

```bibtex
@inproceedings{huiskes2008mirflickr,
  title={The MIR Flickr Retrieval Evaluation},
  author={Huiskes, Mark J. and Lew, Michael S.},
  booktitle={Proceedings of the 2008 ACM International Conference on Multimedia Information Retrieval},
  pages={39--43},
  year={2008},
  doi={10.1145/1460096.1460104}
}
```

## Results and Reproducibility Materials Accompanying This Study

- The evaluation for the current revision uses a consistent 96-bit byte-packed packet format with 7 data bytes and 5 bytes reserved for ECC storage. The 5 bytes contain 35 effective ECC bits and 5 alignment bits. Do not describe this format as standard BCH(96,56).
- The default training payload is a seven-character string drawn from a 62-symbol alphanumeric alphabet.
- The current manuscript uses 3,000 CH15k validation images. The 19 private images in the internal `water_test_4k` set are not used.
- The [manifests directory](../manifests/) contains the split and payload files. Checkpoints and evaluation scripts are available from the corresponding author on reasonable request, subject to third-party licensing and dataset terms.

# DeltaMark 公共数据集与引用链接

本文使用两个公开图像数据源。

## CrowdHuman / CH15k

- 数据集主页：https://www.crowdhuman.org/
- 论文链接：https://arxiv.org/abs/1805.00123
- 简介：CrowdHuman 是面向密集人群检测的公开基准，提供全身、可见区域和头部标注，适合行人检测、遮挡分析和跨数据集评估。
- 本文使用：从 CrowdHuman 图像形成 CH15k 的 15,000 张图像集合，其中 12,000 张用于训练、3,000 张用于验证。文件名、字节数和 SHA-256 已核验。
- 数据共享：请按 CrowdHuman 原始许可与使用条款获取图像。本链接页不提供图片包或重新分发授权。

@article{shao2018crowdhuman,
  title={CrowdHuman: A Benchmark for Detecting Human in a Crowd},
  author={Shao, Shuai and Zhao, Zijian and Li, Boxun and Xiao, Tete and Yu, Gang and Zhang, Xiangyu and Sun, Jian},
  journal={arXiv preprint arXiv:1805.00123},
  year={2018}
}

## MIRFLICKR-25000

- 数据集主页（旧站，可能超时）：https://press.liacs.nl/mirflickr/
- 论文链接（可用于访问失败时核对）：https://doi.org/10.1145/1460096.1460104
- 简介：MIRFLICKR-25000 包含 25,000 张 Flickr 图像，是跨模态检索与图像内容评估的公开基准。
- 本文使用：使用其中一个 994 图像子集做跨数据集泛化评估；没有用于训练 DeltaMark。
- 数据共享：本资料包含[994 张子集图像的清单](../manifests/covers_mirflickr_994.jsonl)。原始图像按上游条款获取。

@inproceedings{huiskes2008mirflickr,
  title={The MIR Flickr Retrieval Evaluation},
  author={Huiskes, Mark J. and Lew, Michael S.},
  booktitle={Proceedings of the 2008 ACM International Conference on Multimedia Information Retrieval},
  pages={39--43},
  year={2008},
  doi={10.1145/1460096.1460104}
}

## 与本文配套的结果与可复现材料

- 当前修回评估使用统一 96-bit byte-packed packet：7 个数据字节 + 5 个存储 ECC 字节，其中 35 个有效 ECC bits + 5 个 alignment bits；不要写成标准 BCH(96,56)。
- 默认训练载荷为 62-symbol alphanumeric 七字符。
- 当前主文使用 3,000 张 CH15k 验证图；不使用内部 `water_test_4k` 19 张私人图像。
- [清单目录](../manifests/)包含划分和载荷清单。checkpoint 和评估脚本可向通讯作者合理请求，须满足第三方许可与数据条款。