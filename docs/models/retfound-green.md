# RETFound-Green

RETFound-Green asks whether a retinal foundation model needs hospital-scale data and computing. It was
trained on 75,000 public photographs, against [RETFound](retfound.md)'s 904,170, with what its authors
put at 400 times less computation. It is small enough to run on an ordinary computer and loads
in a few lines with no access form.

**Its licence excludes companies and any project a company takes part in** (section 2).

## 1. Code reference

- **Repository:** https://github.com/justinengelmann/RETFound_Green
- **Version described here:** commit `767c77ec` (2025-06-06); weights release `v0.1`
- **Most recent commit:** 2025-06
- **Training code included:** Yes, in this repository — `Training_and_eval_code/`
- **Language and how it runs:** Python with `timm`; the README's snippet loads the model without cloning the repository

## 2. License

- **Code:** "Justin's Custom Non-Commercial Research Licence": non-commercial research only. The permission **does not extend** to for-profit organisations, nor to any project where one provides funding, resources or people, or may review or own the results, without prior written permission
- **Model weights:** Same as code

## 3. Major publications by the authors

- Engelmann J, Bernabeu MO. *Training a high-performance retinal foundation model with half-the-data
  and 400 times less compute.* Nature Communications 2025;16:6862. DOI:
  [10.1038/s41467-025-62123-z](https://doi.org/10.1038/s41467-025-62123-z)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None. A feature vector
- **Input grid:** 392×392, resized with aspect ratio ignored
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `img_size=(392, 392)` and `T.Resize((392, 392))` in the README
- **Input expected:** A photograph cropped to the field of view
- **Preprocessing in the published code:** resize, then a mean and standard deviation of **0.5** on every channel — not the ImageNet constants the other models here use

## 5. Architecture

- **Family:** Vision transformer, ViT-Small with patch size 14, starting from general-purpose DINOv2 weights
- **Parameters:** Not stated in the text read; the weights file is 87 MB
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| AIROGS, a random 53,327 | Pre-training | Not used: pre-training needs no labels | Yes: the subset is published in the repository |
| DDR, all | Pre-training | Not used: pre-training needs no labels | Not applicable |
| ODIR-2019, all | Pre-training | Not used: pre-training needs no labels | Not applicable |

None of the three is catalogued here, and the authors state that none was used for evaluation. [BRSET](../datasets/brset.md), [IDRiD](../datasets/idrid.md) and Messidor-2 are their test sets, not training data.

## 7. Weights

- **Publicly available:** Yes, with no registration
- **Download URL:** https://github.com/justinengelmann/RETFound_Green/releases/download/v0.1/retfoundgreen_statedict.pth
- **Format and size:** PyTorch `.pth`, 87 MB; an ONNX file is also released
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| [BRSET](../datasets/brset.md), [IDRiD](../datasets/idrid.md), Messidor-2, retinopathy of prematurity, Retina, JSIEC | Several tasks, against RETFound and RETFound-DE | "generally performs best"; no single figure recorded here | Nat Commun 2025 |

**Cardiovascular outcomes:** none tested in the text read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- The authors note that none of their evaluation datasets came from Africa.
- The evaluation is mostly by linear probing: the encoder is left as it is and only a simple classifier
  is fitted on its output.

---

**Links and license last checked:** 2026-12-29
