# RETFound Plus

RETFound Plus is a general-purpose reader of retinal photographs built for **prediction over time**.
Where [RETFound](retfound.md) learned from single pictures, this model was shown pairs of photographs
of the same eye taken at different visits, and learned to anticipate the later one from the earlier.
Its published code adapts it to time-to-event questions: who develops a condition, and when.

Of the models in this catalogue it is the one most directly aimed at future cardiovascular events.
The adapted cardiovascular weights are not among the files released.

## 1. Code reference

- **Repository:** https://github.com/jaranwayne/RETFound-Plus
- **Version described here:** commit `40a0c687` (2026-12-07)
- **Most recent commit:** 2026-12
- **Training code included:** Fine-tuning code, yes, in this repository. The README offers no pre-training code
- **Language and how it runs:** Python 3.8 with PyTorch 1.9; `main_finetune.py`, fed a table of image, years to event, and whether it happened

## 2. License

- **Code:** CC BY-NC 4.0 — **non-commercial**
- **Model weights:** CC BY-NC 4.0, stated explicitly for the weights too

## 3. Major publications by the authors

- Wang Z, Zhou Y, Wu Y, et al. *Time and person sensitive foundation model for disease prediction and
  risk stratification.* npj Digital Medicine 2026;9:444. DOI:
  [10.1038/s41746-026-02524-6](https://doi.org/10.1038/s41746-026-02524-6)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None. A feature vector; once adapted, a risk score per photograph
- **Input grid:** 224×224, reached by a bicubic resize and a central crop
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `--input_size 224` in `script.sh`; the resize and crop in `util/datasets.py`
- **Input expected:** A photograph cropped to the retina — the authors removed the background with a circular crop. External validation used macula-centred photographs
- **Preprocessing in the published code:** resize, centre crop, ImageNet mean and standard deviation

## 5. Architecture

- **Family:** Vision transformer, ViT-Large with patch size 16, trained as a student that imitates a slowly updated copy of itself
- **Parameters:** Unknown — not stated in the text read
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Shanghai Diabetes Prevention Program, Nicheng Diabetes Screening Project and Shanghai Integration Model: 1,304,292 photographs, 304,345 people | Pre-training | Not used: pre-training needs no labels | Not applicable |
| Diabetes Progression Study, 11,938 people | Fine-tuning for the results in section 8 | The study's diagnostic criteria | Yes, in the paper |

No public dataset is named as pre-training data, so every dataset catalogued here is held out as far as the paper says.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://drive.google.com/file/d/150SkrWO75z6evZkWCCfBtqFSHpNWuDFN/view (pre-trained encoder)
- **Format and size:** PyTorch `.pth`, size not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| Diabetes Progression Study, internal | 5-year stroke, C-index | 0.812 (95% CI 0.799–0.825); RETFound 0.738 | npj Digit Med 2026 |
| Diabetes Progression Study, internal | 5-year myocardial infarction, C-index | 0.944 (0.924–0.963); RETFound 0.919 | npj Digit Med 2026 |
| Diabetes Progression Study, internal | 5-year hypertension, C-index | 0.753 (0.744–0.763); RETFound 0.649 | npj Digit Med 2026 |
| External cohorts | 5-year stroke, gain over RETFound | up to 0.127 | npj Digit Med 2026 |
| External cohorts | 5-year myocardial infarction, gain over RETFound | up to 0.109 | npj Digit Med 2026 |

The C-index is the chance that, of two people, the one who had the event sooner was given the higher
risk. **The external rows are gains, not levels**: the absolute external values are in the paper's
Supplementary Table 4, which was not read, and the authors say external performance was weaker than
internal.

**Compared with age, sex or a clinical risk score?** No such comparison was found in the main text.
The comparisons there are with other image models. A 0.944 for heart attack should be read with
that in mind, because age alone separates people well in a cohort with a wide age range.

These are the authors' measurements, not this atlas's.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- The authors found it worked better in women than in men, and better on one camera than another, for
  hypertension.
- Pre-training data are Chinese health-check and diabetes cohorts, 35.3% of them women.

---

**Links and license last checked:** 2026-12-29
