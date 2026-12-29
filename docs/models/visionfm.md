# VisionFM

VisionFM is a family of general-purpose eye-image readers, one for each of eight kinds of image. This
page describes the **colour-fundus** one. Its authors aimed at breadth: disease recognition, forecasting
glaucoma progression, outlining structures, and estimating blood-test results from an eye photograph.

## 1. Code reference

- **Repository:** https://github.com/ABILab-CUHK/VisionFM
- **Version described here:** commit `648ab089` (2025-06-19)
- **Most recent commit:** 2025-06
- **Training code included:** Yes, in this repository — `main_pretrain.py`, with fine-tuning code
- **Language and how it runs:** Python 3.8 with PyTorch

## 2. License

- **Code:** CC BY-NC 4.0 — **non-commercial**
- **Model weights:** Not stated separately

## 3. Major publications by the authors

- Qiu J, Wu J, Wei H, et al. *Development and Validation of a Multimodal Multitask Vision Foundation
  Model for Generalist Ophthalmic Artificial Intelligence.* NEJM AI 2024;1(12):AIoa2300221. DOI:
  [10.1056/AIoa2300221](https://doi.org/10.1056/AIoa2300221) · preprint
  [arXiv:2310.04992](https://arxiv.org/abs/2310.04992)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None. A feature vector
- **Input grid:** 224×224; the fine-tuning script resizes with aspect ratio ignored for evaluation
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `--input_size` in `main_pretrain.py`; the resize in `finetune_visionfm_for_multiclass_classification.py`
- **Input expected:** A colour fundus photograph. The other seven image types have their own encoders
- **Preprocessing in the published code:** resize and normalisation

## 5. Architecture

- **Family:** Vision transformer, ViT-Base with patch size 16 (defaults in `main_pretrain.py`)
- **Parameters:** Unknown — not stated in the text read
- **Single model or ensemble:** Single model per image type

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| 3.4 million images of eight kinds, from more than 500,000 people | Pre-training | Not used: pre-training needs no labels | Not applicable |

The number of colour-fundus photographs among them, and which public datasets they include, was not established. **Treat no public dataset as held out without checking the paper.**

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://drive.google.com/file/d/13uWm0a02dCWyARUcrCdHZIcEgRfBmVA4/view (fundus encoder)
- **Format and size:** PyTorch `.pth`, size not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| External set, not named in the abstract | Diabetic retinopathy recognition, AUROC | 0.945 (95% CI 0.934–0.956) | NEJM AI 2024 |
| 8,217 people | 38 blood and biochemistry markers, average accuracy | 78.6% | arXiv 2023 |

**Cardiovascular outcomes:** none tested in the preprint text read. The markers were blood count, liver, kidney, glucose and lipid tests, not blood pressure or events.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- The authors say the pre-training population may be biased towards Chinese patients.

---

**Links and license last checked:** 2026-12-29
