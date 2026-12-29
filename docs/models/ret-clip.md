# RET-CLIP

RET-CLIP matches a patient's **pair of retinal photographs**, left and right, to a written clinical report.
It learned from routine reports at one Beijing hospital, **in Chinese**, so phrases put to it have to be in
Chinese as well. Its image half can be used alone.

## 1. Code reference

- **Repository:** https://github.com/sStonemason/RET-CLIP
- **Version described here:** commit `0b7843b1` (2026-12-29)
- **Most recent commit:** 2026-12
- **Training code included:** Yes, in this repository
- **Language and how it runs:** Python with PyTorch, on the Chinese-CLIP code

## 2. License

- **Code:** The LICENSE file is CC BY-NC 4.0 — **non-commercial**
- **Model weights:** CC BY-NC 4.0

## 3. Major publications by the authors

- Du J, Guo J, Zhang W, et al. *RET-CLIP: A Retinal Image Foundation Model Pre-trained with Clinical
  Diagnostic Reports.* MICCAI 2024, pp. 709–719. DOI:
  [10.1007/978-3-031-72390-2_66](https://doi.org/10.1007/978-3-031-72390-2_66) · preprint
  [arXiv:2405.14137](https://arxiv.org/abs/2405.14137)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None fixed. A similarity between photographs and text, or a feature vector
- **Input grid:** 224×224
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `"input_resolution": 224` in `RET_CLIP/clip/utils.py`
- **Input expected:** Two photographs, left and right eye
- **Preprocessing in the published code:** resize and normalisation

## 5. Architecture

- **Family:** Vision transformer, ViT-Base with patch size 16, and a Chinese RoBERTa text model
- **Parameters:** Unknown — not stated
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Beijing Tongren Hospital: 193,865 patients, two photographs and one report each | Pre-training | Routine clinical reports | Not applicable |

No public dataset is used for pre-training, so every dataset catalogued here is held out as far as the paper says.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://drive.google.com/file/d/1lYrAg5qzFbNghEW-3UB36v9WL-mo5eN9/view
- **Format and size:** PyTorch, size not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| [IDRiD](../datasets/idrid.md), linear probe | Diabetic retinopathy, AUROC | 0.856 | MICCAI 2024 |
| JSIEC, linear probe | Several eye diseases, AUROC | 0.982 | MICCAI 2024 |
| ODIR, fine-tuned | Several eye diseases, AUROC | 0.917 | MICCAI 2024 |

**Cardiovascular outcomes:** none tested in the text read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

- **A single photograph gives poorly aligned results unless the call is changed.** With one eye the code
  skips a layer that was used in training. An author's advice is to pass the same photograph as both eyes
  ([issue 5](https://github.com/sStonemason/RET-CLIP/issues/5)). Not checked by this atlas.

## 11. Notes

- A successor, [RET-CLIP+](https://github.com/sStonemason/RET-CLIP-PLUS), has code but no weights yet.
- [ViLReF](vilref.md) comes from an overlapping group and the same hospital.

---

**Links and license last checked:** 2026-12-29
