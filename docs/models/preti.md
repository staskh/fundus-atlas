# PRETI

PRETI is a general-purpose reader of retinal photographs that was also told each patient's **age and
sex** while it learned, and was shown pairs of photographs of the same person. The idea is that both are
nearly always recorded, whereas written reports are costly to obtain.

For cardiovascular work that is a point to watch: age and sex are themselves the strongest simple
predictors of cardiovascular disease.

## 1. Code reference

- **Repository:** https://github.com/MICV-yonsei/PRETI
- **Version described here:** commit `2ac2b0f1` (2025-08-01)
- **Most recent commit:** 2025-08
- **Training code included:** Yes, in this repository — `run_train.py` and three reduced variants
- **Language and how it runs:** Python 3.11 with PyTorch

## 2. License

- **Code:** **None stated** — no LICENSE file
- **Model weights:** **None stated**

## 3. Major publications by the authors

- Lee Y, Han W, Jun Y, et al. *PRETI: Patient-Aware Retinal Foundation Model via Metadata-Guided
  Representation Learning.* MICCAI 2025, pp. 523–533. DOI:
  [10.1007/978-3-032-04927-8_50](https://doi.org/10.1007/978-3-032-04927-8_50) · preprint
  [arXiv:2505.12233](https://arxiv.org/abs/2505.12233)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None. A feature vector
- **Input grid:** 224×224
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `--input_size` in `misc/util.py`
- **Input expected:** For training: paired photographs at 512×512, with a mask of the retina and the patient's age and sex
- **Preprocessing in the published code:** random crops for training; the evaluation path was not read

## 5. Architecture

- **Family:** Vision transformer, ViT-Base released (ViT-Small also reported), pre-trained as a masked autoencoder
- **Parameters:** Unknown — not stated
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Six institutions including UK Biobank: 1,017,549 photographs, 292,006 patients | Pre-training | Age and sex from records | Not applicable |

**UK Biobank is pre-training data here**, so a UK Biobank result for this model is not an external one. The other five institutions are not named.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://drive.google.com/file/d/1mEFm3bxSPPOm4bLPC9Ey64oeq-6F0S0G/view (`preti-vitb`)
- **Format and size:** PyTorch, size not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| Authors' own data | Coronary artery calcium, AUROC | 0.899; RETFound 0.890 | MICCAI 2025 |
| Authors' own data | Kidney function (eGFR), AUROC | 0.699 | MICCAI 2025 |
| Messidor-2 | Diabetic retinopathy, AUROC | 0.866; RETFound 0.864 | MICCAI 2025 |
| [PAPILA](../datasets/papila.md) | Glaucoma, AUROC | 0.879; RETFound 0.855 | MICCAI 2025 |

Coronary artery calcium is measured by a CT scan and marks existing disease in the heart's arteries.
It was the only cardiovascular measure tested; strokes, heart attacks and blood pressure were not. The
calcium result is **internal only**, and no comparison with age and sex alone was found.

These are the authors' measurements, not this atlas's.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- The author list includes Mediwhale, a company that sells retinal cardiovascular-risk software. That is a reason to look for independent confirmation, not a finding against the work.

---

**Links and license last checked:** 2026-12-29
