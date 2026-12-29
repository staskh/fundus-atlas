# UrFound

UrFound is one general-purpose reader for two kinds of eye image: colour photographs and OCT scans, which
show the retina in cross-section. While learning to fill in hidden parts of a picture it was also given
short written descriptions of the disease labels.

## 1. Code reference

- **Repository:** https://github.com/yukkai/UrFound
- **Version described here:** commit `6678be52` (2025-12-28)
- **Most recent commit:** 2025-12
- **Training code included:** Yes, in this repository — `main_pretrain_urfound.py`
- **Language and how it runs:** Python 3.7 with PyTorch 1.8

## 2. License

- **Code:** MIT
- **Model weights:** MIT (Hugging Face record)

## 3. Major publications by the authors

- Yu K, Zhou Y, Bai Y, et al. *UrFound: Towards Universal Retinal Foundation Models via
  Knowledge-Guided Masked Modeling.* MICCAI 2024, pp. 753–762. DOI:
  [10.1007/978-3-031-72390-2_70](https://doi.org/10.1007/978-3-031-72390-2_70) · preprint
  [arXiv:2408.05618](https://arxiv.org/abs/2408.05618)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None. A feature vector
- **Input grid:** 224×224
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `img_size=224` in `util/model_urfound.py`; `--input_size 224` for fine-tuning
- **Input expected:** A colour fundus photograph or an OCT scan
- **Preprocessing in the published code:** resize and ImageNet mean and standard deviation

## 5. Architecture

- **Family:** Vision transformer, ViT-Base with patch size 16
- **Parameters:** Unknown — not stated
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Kaggle EyePACS, the collection behind [EyeQ](../datasets/eyeq.md) | Pre-training | Labels turned into descriptions | No |
| [STARE](../datasets/stare.md) | Pre-training | Labels turned into descriptions | No |
| [ARIA](../datasets/aria-dataset.md) | Pre-training | Labels turned into descriptions | No |
| [Drishti-GS](../datasets/drishti-gs.md) | Pre-training | Labels turned into descriptions | No |
| [G1020](../datasets/g1020.md) | Pre-training | Labels turned into descriptions | No |
| [HRF](../datasets/hrf.md) | Pre-training | Labels turned into descriptions | No |
| [ORIGA](../datasets/origa.md) | Pre-training | Labels turned into descriptions | No |
| [Chákṣu](../datasets/chaksu.md) | Pre-training | Labels turned into descriptions | No |
| [DeepDRiD](../datasets/deepdrid.md) | Pre-training | Labels turned into descriptions | No |
| Sixteen further public photograph collections, and one OCT collection | Pre-training | Labels turned into descriptions | No |

103,786 photographs from 25 collections, read from `datasets_fundus` in `util/dataset.py`. **None of the eight catalogued sets above is held out.** IDRiD, PAPILA and Messidor are not in that list.

## 7. Weights

- **Publicly available:** Yes, no registration
- **Download URL:** https://huggingface.co/yyyyk/UrFound — `urfound_mm.pth`
- **Format and size:** PyTorch `.pth`, about 1.8 GB
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| APTOS | Diabetic retinopathy, AUROC | 94.86%; RETFound 94.26% | MICCAI 2024 |
| [IDRiD](../datasets/idrid.md) | Diabetic retinopathy, AUROC | 85.22%; RETFound 83.33% | MICCAI 2024 |
| [PAPILA](../datasets/papila.md) | Glaucoma, AUROC | 78.32%; RETFound 74.36% | MICCAI 2024 |

**Cardiovascular outcomes:** none tested in the text read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- Both code and weights are under a permissive licence, which is uncommon in this group. The pre-training photographs keep their own terms.

---

**Links and license last checked:** 2026-12-29
