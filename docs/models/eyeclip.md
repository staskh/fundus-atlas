# EyeCLIP

EyeCLIP is one general-purpose reader for eleven kinds of eye image, colour photographs among them, trained
partly alongside angiography reports. Its authors adapted it to predict stroke and heart attack in UK
Biobank.

**Its text-matching results could not be reproduced by outside users with the released file** (section 10).

## 1. Code reference

- **Repository:** https://github.com/Michi-3000/EyeCLIP
- **Version described here:** commit `2fcf6034` (2026-03-13)
- **Most recent commit:** 2026-03
- **Training code included:** Yes, in this repository — `CLIP_ft_all_1enc_all.py`
- **Language and how it runs:** Python with PyTorch, on OpenAI's CLIP

## 2. License

- **Code:** **None stated** — no LICENSE file; a [request for one](https://github.com/Michi-3000/EyeCLIP/issues/11) is open
- **Model weights:** **None stated**

## 3. Major publications by the authors

- Shi D, Zhang W, Yang J, et al. *A multimodal visual–language foundation model for computational
  ophthalmology.* npj Digital Medicine 2025;8:381. DOI:
  [10.1038/s41746-025-01772-2](https://doi.org/10.1038/s41746-025-01772-2)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None fixed. A similarity between image and text, or a feature vector
- **Input grid:** 224×224; for evaluation the shorter side is resized to 256 and the central 224×224 cut out
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `build_transform` in `util/datasets.py`; 224 is stated in the paper's Methods
- **Input expected:** A photograph cropped to the field of view
- **Preprocessing in the published code:** resize, centre crop, ImageNet mean and standard deviation in the fine-tuning path

## 5. Architecture

- **Family:** CLIP's ViT-Base with patch size 32 (`ViT-B/32` in the scripts)
- **Parameters:** Unknown — not stated in the text read
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| 227 Chinese hospitals: 2,777,593 images of eleven kinds, 128,554 people, 11,180 reports | Pre-training | Angiography reports, for some | Not applicable |

No public dataset is named as pre-training data. All participants were of Chinese ethnicity.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://drive.google.com/file/d/1kWpbDqFCFt4j8RkYqacV4nl-aCKZfqZr/view — replaced in February 2026 because the earlier file's text half was corrupted (README)
- **Format and size:** PyTorch `.pt`, size not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| UK Biobank | Stroke, AUROC | 0.641 | npj Digit Med 2025 |
| UK Biobank | Myocardial infarction, AUROC | 0.596 | npj Digit Med 2025 |
| [IDRiD](../datasets/idrid.md) | Diabetic retinopathy, AUROC | 0.835; RETFound 0.826 | npj Digit Med 2025 |

The UK Biobank figures are for a version **trained and tested within UK Biobank**, one right-eye photograph
per person, so they are internal results. No horizon in years, and no comparison with age, sex or a
clinical risk score, was found in the text read.

These are the authors' measurements, not this atlas's.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

- **Text matching without adaptation does not reproduce.** Two users report 0.459 and 0.461 AUROC on an OCT
  set where the paper reports 0.776, and one reports 0.543 on IDRiD
  ([issue 12](https://github.com/Michi-3000/EyeCLIP/issues/12),
  [issue 13](https://github.com/Michi-3000/EyeCLIP/issues/13)). Open, unanswered.
- **The released text half may be the original, untrained one.** A user reports 148 of 149 of its components
  identical to OpenAI's public CLIP, in the February 2026 file
  ([issue 14](https://github.com/Michi-3000/EyeCLIP/issues/14)). Open, unanswered.

These are other users' reports; this atlas has not checked them. They concern the text half, not the image
half that the UK Biobank results rest on.

## 11. Notes

- The authors report better results in East Asian than in other populations.

---

**Links and license last checked:** 2026-12-29
