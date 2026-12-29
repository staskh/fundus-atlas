# RETFound

RETFound is a general-purpose reader of retinal photographs. It was shown about 900,000 of them with
most of each picture hidden and learned to fill in the rest, so it needed no diagnoses to learn from.
What it returns is a list of numbers summarising the photograph. Somebody else then trains a small
additional step on labelled cases to turn those numbers into an answer. It was the first widely used
retinal model of this kind, and most of the later ones are compared with it.

**It is not a cardiovascular predictor as downloaded.** Its authors adapted it to predict heart
failure, heart attack and stroke, but did not list those adapted weights among the ones they release.

## 1. Code reference

- **Repository:** https://github.com/rmaphoh/RETFound
- **Version described here:** commit `42bae988` (2026-11-17)
- **Most recent commit:** 2026-11
- **Training code included:** Fine-tuning code, yes, in this repository. Pre-training code for the masked-autoencoder models was not found in it; the paper points to the earlier `RETFound_MAE` repository name for training code
- **Language and how it runs:** Python with PyTorch; `sh train.sh` runs `main_finetune.py`. A notebook, `latent_feature.ipynb`, extracts feature vectors. A Keras version is at https://github.com/uw-biomedical-ml/RETFound_MAE

## 2. License

- **Code:** CC BY-NC 4.0 — **non-commercial**
- **Model weights:** Not stated separately. The Hugging Face records name no licence, so the repository's CC BY-NC 4.0 is the only statement found

## 3. Major publications by the authors

- Zhou Y, Chia MA, Wagner SK, et al. *A foundation model for generalizable disease detection from
  retinal images.* Nature 2023;622:156–163. DOI:
  [10.1038/s41586-023-06555-x](https://doi.org/10.1038/s41586-023-06555-x)
- Zhou Y, Wang Z, Wu Y, et al. *Understanding pre-training data effects in retinal foundation models
  using two large fundus cohorts.* Nature Communications 2026;17:3309. DOI:
  [10.1038/s41467-026-70077-z](https://doi.org/10.1038/s41467-026-70077-z) — introduces the Moorfields
  and Shanghai checkpoints

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None. A feature vector — 1,024 numbers for the masked-autoencoder encoder
- **Input grid:** 224×224. For evaluation the shorter side is resized to 256 and the **central 224×224 is cut out**, so a strip around the edge of the photograph is discarded
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `--input_size 224` in `train.sh`; the resize and crop in `build_transform`, `util/datasets.py`. The script's own default is 256, so the flag matters
- **Input expected:** A colour photograph already cropped to the field of view. The authors did this with [AutoMorph](../projects/automorph.md) (paper, Methods)
- **Preprocessing in the published code:** bicubic resize, centre crop, ImageNet mean and standard deviation. No field-of-view crop is performed for you

## 5. Architecture

- **Family:** Vision transformer (an image is cut into small tiles that are read together), ViT-Large. Patch size 16 for the masked-autoencoder checkpoints
- **Parameters:** about 300 million (README)
- **Single model or ensemble:** One model per checkpoint

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| MEH-MIDAS, 815,468 photographs | Pre-training, `natureCFP` | Not used: pre-training needs no labels | Not applicable |
| Kaggle EyePACS, the collection behind [EyeQ](../datasets/eyeq.md), 88,702 photographs | Pre-training, `natureCFP` | Not used: pre-training needs no labels | Not applicable |
| Moorfields Eye Hospital, 904,170 photographs | Pre-training, the two `meh` checkpoints | Not used: pre-training needs no labels | Not applicable |
| Shanghai Diabetes Prevention Program, 904,170 photographs | Pre-training, the two `shanghai` checkpoints | Not used: pre-training needs no labels | Not applicable |

MEH-MIDAS is 37,401 patients **with diabetes** seen at one London hospital, so the model's idea of an
ordinary retina is a diabetic clinic's. The original checkpoint has seen the EyePACS photographs, so
[EyeQ](../datasets/eyeq.md) is not a held-out set for it.

## 7. Weights

- **Publicly available:** Yes, behind a Hugging Face account and an access form
- **Download URL:** five colour-fundus checkpoints:
  [mae_natureCFP](https://huggingface.co/YukunZhou/RETFound_mae_natureCFP) (the 2023 paper's),
  [mae_meh](https://huggingface.co/YukunZhou/RETFound_mae_meh),
  [mae_shanghai](https://huggingface.co/YukunZhou/RETFound_mae_shanghai),
  [dinov2_meh](https://huggingface.co/YukunZhou/RETFound_dinov2_meh) and
  [dinov2_shanghai](https://huggingface.co/YukunZhou/RETFound_dinov2_shanghai). A sixth,
  `mae_natureOCT`, reads OCT scans and is outside this atlas. Checkpoints already adapted to eye-disease
  datasets are linked from
  [BENCHMARK.md](https://github.com/rmaphoh/RETFound/blob/main/BENCHMARK.md); **none is cardiovascular**
- **Format and size:** PyTorch `.pth`, one per checkpoint
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| MEH-AlzEye, internal | 3-year heart failure, AUROC | 0.794 (95% CI 0.792–0.797) | Nature 2023 |
| MEH-AlzEye, internal | 3-year myocardial infarction, AUROC | 0.737 (0.731–0.743) | Nature 2023 |
| MEH-AlzEye, internal | 3-year ischaemic stroke, AUROC | 0.754 (0.752–0.756) | Nature 2023 |
| UK Biobank, external | 3-year heart failure, AUROC | 0.674 | Hou 2025 |
| UK Biobank, external | 3-year myocardial infarction, AUROC | 0.594 | Hou 2025 |
| UK Biobank, external | 3-year ischaemic stroke, AUROC | 0.586 | Hou 2025 |

AUROC is the chance that the model scores a person who went on to have the event above one who did
not; 0.5 is a coin toss. **The external figures are far lower than the internal ones.** The external
rows come from Hou et al., [arXiv:2502.06289](https://arxiv.org/abs/2502.06289), a comparison with
DINOv2 that shares an author with RETFound; its abstract quotes only the internal range.

**Compared with age?** Partly. For myocardial infarction the authors compared against a logistic
regression on age and varied the age gap between cases and controls. Age did well when the gap was
about six years and clearly worse than the image model when it was small. No comparison with a
clinical risk score was found in the text read.

These are the authors' measurements, not this atlas's.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

- **The feature-extraction notebook normalises images differently from the training code.**
  `latent_feature.ipynb` rescales each photograph by its own mean and standard deviation, while
  `util/datasets.py` uses the ImageNet constants. Feature vectors from the notebook are therefore not
  computed the way the fine-tuning code computes them. Read in both files at `42bae988`; reported
  upstream as [issue 53](https://github.com/rmaphoh/RETFound/issues/53), open.

## 11. Notes

- The authors' own words for the systemic tasks are that overall performance "was limited".
- **Cardiovascular versions by other groups:** RetiAF, for atrial fibrillation, and HyMNet, for
  hypertension, both with weights. See [CVD.md](../CVD.md) §4.
- Copies exist on Hugging Face and Kaggle under other accounts. Use the authors' records above.
- [RETFound Plus](retfound-plus.md), [RETFound-Green](retfound-green.md) and
  [RETFound-DE](retfound-de.md) are separate models by overlapping or different groups, not versions
  of this one. [RetiZero](retizero.md) is built on top of it.

---

**Links and license last checked:** 2026-12-29
