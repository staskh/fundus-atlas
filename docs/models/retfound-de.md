# RETFound-DE

RETFound-DE, also written DERETFound, tests whether **artificial** photographs can stand in for scarce
real ones. It was pre-trained first on about one million generated retinal images, then on 150,786 real
ones — a sixth of what [RETFound](retfound.md) used — and its authors report results as good or better.

## 1. Code reference

- **Repository:** https://github.com/Jonlysun/DERETFound
- **Version described here:** commit `01835850` (2024-08-19)
- **Most recent commit:** 2024-08
- **Training code included:** Yes, in this repository — `main_pretrain.py` and `mae_pretrain.sh`, with fine-tuning code
- **Language and how it runs:** Python 3.8 with PyTorch 1.13; `main_finetune.py`, plus a local web demo, `app.py`

## 2. License

- **Code:** CC BY-NC 4.0 — **non-commercial**
- **Model weights:** Not stated separately in the README

## 3. Major publications by the authors

- Sun Y, Tan W, Gu Z, et al. *A data-efficient strategy for building high-performing medical foundation
  models.* Nature Biomedical Engineering 2025;9:539–551. DOI:
  [10.1038/s41551-025-01365-0](https://doi.org/10.1038/s41551-025-01365-0)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None. A feature vector; the released fine-tuned versions emit eye-disease grades
- **Input grid:** 224×224. For evaluation the shorter side is resized to 256 and the central 224×224 cut out
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `--input_size`, default 224, in `main_finetune.py`; the resize and crop in `util/datasets.py`
- **Input expected:** A colour fundus photograph
- **Preprocessing in the published code:** bicubic resize, centre crop, ImageNet mean and standard deviation

## 5. Architecture

- **Family:** Vision transformer, ViT-Large with patch size 16 (`vit_large_patch16`)
- **Parameters:** Unknown — not stated in the material read
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| About one million generated photographs | Pre-training, first stage | Generated from disease labels | Not applicable |
| AIROGS, DDR, ODIR-2019 and one further dataset: 150,786 photographs | Pre-training, second stage | Not used: pre-training needs no labels | Not applicable |

The three named datasets are as the [RETFound-Green](retfound-green.md) paper describes them; the fourth was not established. Check the paper before treating any public set as held out.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://zenodo.org/records/13340936 — the pre-trained model and versions fine-tuned for eye disease
- **Format and size:** PyTorch checkpoints; sizes not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| Nine public datasets, four eye-disease tasks | Against RETFound | "as well or better" | Nat Biomed Eng 2025, abstract |

**Cardiovascular outcomes:** none mentioned in the abstract or README; the paper's full text was not read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- The image generator is released as well. As with [RLAD](rlad.md), its output is not evidence about any patient.

---

**Links and license last checked:** 2026-12-29
