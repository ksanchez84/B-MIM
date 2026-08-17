# B-MIM: Biased Masked Image Modeling for Generalizable Segmentation of Fine-Grained Anatomical Structures

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Official repository for **B-MIM**, accepted at the [MedAGI Workshop](https://medagi2026.github.io/#/call-for-papers) at ** MICCAI 2026 **.

> Sebastián González¹, Karen Sanchez², José M. Saavedra³, Marcelo Pizarro³, Bernard Ghanem²
>
> ¹ Universidad de Chile, Santiago, Chile
> ² King Abdullah University of Science and Technology (KAUST), Saudi Arabia
> ³ Universidad de los Andes, Santiago, Chile
>
> Correspondence: sebagonzalez@ug.uchile.cl

**Paper:** link to the camera-ready PDF / proceedings will be added here once available.

---

## Abstract

Self-supervised pretraining enables transferable representations for medical imaging, yet most CT encoders remain biased toward coarse semantic understanding, limiting their sensitivity to fine-grained anatomical structures such as vessels or small tumors. In this paper, we introduce Biased Masked Image Modeling (B-MIM), a modification of the iBOT objective that stochastically reduces global semantic alignment to prioritize local patch reconstruction. This bias encourages the encoder to capture high-frequency morphological details and structural continuity. We curate a multi-institutional CT abdominal dataset of 9,955 filtered studies from 17 public sources and pretrain a 3D Swin Transformer backbone using B-MIM. Across inter-dataset experiments on liver vessel segmentation, the proposed encoder improves topological fidelity (clDice) and achieves competitive Dice scores in tumor segmentation, compared to fully fine-tuned baselines, despite updating only a fraction of the parameters. Our results suggest that reducing global semantic pressure during pretraining enhances generalization to intricate anatomical structures.

## Status

🚧 **Code release in progress.** Training, pretraining, and evaluation code will be added to this repository incrementally. In the meantime, this repository preserves the dataset sources and references that were shared in our anonymous submission for review, plus a skeleton for the upcoming code release.

## Repository structure

```
B-MIM/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── configs/            # training / pretraining configuration files (to be added)
├── scripts/            # entry-point scripts (pretraining, downstream training, evaluation)
└── src/
    ├── datasets/       # data loading and preprocessing utilities
    ├── models/         # 3D Swin Transformer backbone + B-MIM objective
    └── training/       # pretraining and downstream (nnU-Net decoder) training loops
```

## Dataset

We curated a large-scale, multi-institutional abdominal CT cohort from **17 publicly available sources** (9,955 studies, 1,993,194 2D slices after filtering and standardized preprocessing). The curated cohort itself will be released as detailed below; the table lists the original public sources used.

| # | Dataset |
|---|---|
| 1 | AbdomenCT-1K [1] |
| 2 | Adrenal-ACC-Ki67-Seg [2] |
| 3 | AMOS [3] |
| 4 | BTCV [4] |
| 5 | CPTAC-CCRCC [5] |
| 6 | CT-Colonography [6] |
| 7 | CT-Lymph-Nodes [7] |
| 8 | HCC-TACE-Seg [8] |
| 9 | KiTS23 [9] |
| 10 | Mediastinal-Lymph-Node-SEG [10] |
| 11 | Pancreas-CT [11] |
| 12 | Prostate-Anatomical-Edge-Cases [12] |
| 13 | RAOS [13] |
| 14 | rsna2023-abdominal [14] |
| 15 | Spine-Mets-CT-SEG [15] |
| 16 | StageII-Colorectal-CT [16] |
| 17 | TCGA-KIRC [17] |

## Installation

```bash
git clone https://github.com/<your-username>/B-MIM.git
cd B-MIM
pip install -r requirements.txt
```

*(Dependencies will be pinned here once the training code is added.)*

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{gonzalez2026bmim,
  title     = {B-MIM: Biased Masked Image Modeling for Generalizable Segmentation of Fine-Grained Anatomical Structures},
  author    = {Gonz\'alez, Sebasti\'an and Sanchez, Karen and Saavedra, Jos\'e M. and Pizarro, Marcelo and Ghanem, Bernard},
  booktitle = {Proceedings of the MICCAI 2026 Workshop},
  year      = {2026}
}
```

*(Update the `booktitle`/venue details once the final proceedings entry is assigned.)*

## References

1. Moawad, A. W. et al. (2023). AbdomenCT-1K [Data set]. The Cancer Imaging Archive.
2. Moawad, A. W., Ahmed, A. A., ElMohr, M., Eltaher, M., Habra, M. A., Fisher, S., Perrier, N., Zhang, M., Fuentes, D., & Elsayes, K. (2023). Voxel-level segmentation of pathologically-proven Adrenocortical carcinoma with Ki-67 expression (Adrenal-ACC-Ki67-Seg) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/1FPG-VM46
3. Ji, Y., Bai, H., Ge, C., Yang, J., Zhu, Y., Zhang, R., Li, Z., Zhang, L., Ma, W., Wan, X., Luo, P. (2022). AMOS: A Large-Scale Abdominal Multi-Organ Benchmark for Versatile Medical Image Segmentation. NeurIPS, 35, 36722–36732.
4. Landman, B., Xu, Z., Igelsias, J., Styner, M., Langerak, T., Klein, A. (2015). MICCAI Multi-Atlas Labeling Beyond the Cranial Vault — Workshop and Challenge. Proc. MICCAI MALBCV, 5, 12.
5. National Cancer Institute CPTAC (2018). CPTAC-CCRCC (Version 14) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/k9/tcia.2018.oblamn27
6. Smith K., Clark K., Bennett W., Nolan T., Kirby J., Wolfsberger M., Moulton J., Vendt B., Freymann J. (2015). Data From CT COLONOGRAPHY. The Cancer Imaging Archive. https://doi.org/10.7937/K9/TCIA.2015.NWTESAY1
7. Roth, H., Lu, L., Seff, A., Cherry, K. M., Hoffman, J., Wang, S., Liu, J., Turkbey, E., & Summers, R. M. (2015). A new 2.5D representation for lymph node detection in CT [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/K9/TCIA.2015.AQIIDCNM
8. Moawad, A. W., Fuentes, D., Morshid, A., Khalaf, A. M., Elmohr, M. M., Abusaif, A., Hazle, J. D., Kaseb, A. O., Hassan, M., Mahvash, A., Szklaruk, J., Qayyom, A., & Elsayes, K. (2021). Multimodality annotated HCC cases with and without advanced imaging segmentation [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/TCIA.5FNA-0924
9. Heller, N. et al. (2023). The KiTS21 Challenge: Automatic segmentation of kidneys, renal tumors, and renal cysts in corticomedullary-phase CT. arXiv:2307.01984.
10. Idris, T., Somarouthu, S., Jacene, H., LaCasce, A., Ziegler, E., Pieper, S., Khajavi, R., Dorent, R., Pujol, S., Kikinis, R., & Harris, G. (2024). Mediastinal Lymph Node Quantification (LNQ) (Version 1) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/QVAZ-JA09
11. Roth, H., Farag, A., Turkbey, E. B., Lu, L., Liu, J., & Summers, R. M. (2016). Data From Pancreas-CT (Version 2) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/K9/TCIA.2016.tNB1kqBU
12. Thompson, R. F., Kanwar, A., Merz, B., Cohen, E., Fisher, H., Rana, S., Claunch, C., & Hung, A. (2023). Stress-Testing Pelvic Autosegmentation Algorithms Using Anatomical Edge Cases (Version 1) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/QSTF-ST65
13. Luo, X., Li, Z., Zhang, S., Liao, W., Wang, G. (2024). Rethinking abdominal organ segmentation (RAOS) in the clinical scenario: A robustness evaluation benchmark with challenging cases.
14. Rudie, J.D. et al. (2024). The RSNA Abdominal Traumatic Injury CT (RATIC) Dataset. Radiology: Artificial Intelligence, 6(6), e240101. https://doi.org/10.1148/ryai.240101
15. Pieper, S. et al. (2024). Spine metastatic bone cancer: pre and post radiotherapy CT (Spine-Mets-CT-SEG) (Version 1) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/kh36-ds04
16. Tong T., Li M. (2022). Abdominal or pelvic enhanced CT images within 10 days before surgery of 230 patients with stage II colorectal cancer (StageII-Colorectal-CT) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/p5k5-tg43
17. Akin, O., Elnajjar, P., Heller, M., Jarosz, R., Erickson, B. J., Kirk, S., Lee, Y., Linehan, M. W., Gautam, R., Vikram, R., Garcia, K. M., Roche, C., Bonaccio, E., & Filippini, J. (2016). The Cancer Genome Atlas Kidney Renal Clear Cell Carcinoma Collection (TCGA-KIRC) (Version 3) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/K9/TCIA.2016.V6PBVTDR

## License

This project is released under the [MIT License](LICENSE).
