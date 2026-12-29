# KeepFIT

KeepFIT matches a retinal photograph to a written phrase, as [FLAIR](flair.md) does, and adds a small,
carefully written source: pictures and captions taken from four ophthalmology atlases. That collection,
MM-Retinal, was released with it.

## 1. Code reference

- **Repository:** https://github.com/lxirich/MM-Retinal
- **Version described here:** commit `dbbb1f05` (2024-05-21)
- **Most recent commit:** 2024-05
- **Training code included:** Yes, in this repository — `KeepFIT/KeepFIT-CFP/main_pretrain.py`
- **Language and how it runs:** Python 3.8 with PyTorch 1.13

## 2. License

- **Code:** **None stated** — no LICENSE file
- **Model weights:** **None stated**

## 3. Major publications by the authors

- Wu R, Zhang C, Zhang J, et al. *MM-Retinal: Knowledge-Enhanced Foundational Pretraining with Fundus
  Image-Text Expertise.* MICCAI 2024, pp. 722–732. DOI:
  [10.1007/978-3-031-72378-0_67](https://doi.org/10.1007/978-3-031-72378-0_67) · preprint
  [arXiv:2405.11793](https://arxiv.org/abs/2405.11793)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None fixed. A similarity between photograph and phrase, or a feature vector
- **Input grid:** 512×512, with the longer side scaled and the rest padded, as in FLAIR
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `image_size=512` in `KeepFIT/KeepFIT-CFP/keepfit/modeling/model.py`
- **Input expected:** A colour fundus photograph and a list of phrases. A second version reads angiography
- **Preprocessing in the published code:** resize and pad

## 5. Architecture

- **Family:** ResNet-50 for the image and BioClinicalBERT for the text
- **Parameters:** Unknown — not stated
- **Single model or ensemble:** Single model per image type

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Kaggle EyePACS, the collection behind [EyeQ](../datasets/eyeq.md) | Pre-training | Labels turned into descriptions | No |
| [BRSET](../datasets/brset.md) | Pre-training | Labels turned into descriptions | No |
| [IDRiD](../datasets/idrid.md) | Pre-training | Labels turned into descriptions | No |
| [PAPILA](../datasets/papila.md) | Pre-training | Labels turned into descriptions | No |
| [STARE](../datasets/stare.md) | Pre-training | Labels turned into descriptions | No |
| [ARIA](../datasets/aria-dataset.md) | Pre-training | Labels turned into descriptions | No |
| [Drishti-GS](../datasets/drishti-gs.md) | Pre-training | Labels turned into descriptions | No |
| [G1020](../datasets/g1020.md) | Pre-training | Labels turned into descriptions | No |
| [HRF](../datasets/hrf.md) | Pre-training | Labels turned into descriptions | No |
| [ORIGA](../datasets/origa.md) | Pre-training | Labels turned into descriptions | No |
| [Chákṣu](../datasets/chaksu.md) | Pre-training | Labels turned into descriptions | No |
| Nineteen further public collections | Pre-training | Labels turned into descriptions | No |
| MM-Retinal, 2,169 photographs | Pre-training | Captions from four published atlases | No |

Read from the default `--datasets` list in `main_pretrain.py`. The ten catalogued sets above, and EyeQ's photographs, are not held out. The paper also trains a version on a million generated photographs.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://drive.google.com/drive/folders/1hPDt9noBnlL75mBpNKtfaYmTr4oQJBjP
- **Format and size:** PyTorch, sizes not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| [REFUGE](../datasets/refuge.md), fine-tuned | Glaucoma | 0.861; FLAIR 0.831 | MICCAI 2024 |
| [FIVES](../datasets/fives.md), fine-tuned | Eye-disease classification | 0.851; FLAIR 0.835 | MICCAI 2024 |

**Cardiovascular outcomes:** none tested in the text read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- The atlases are published books. Their pictures' copyright is a question for anyone reusing MM-Retinal, separate from the model.

---

**Links and license last checked:** 2026-12-29
