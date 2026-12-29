# RFM

RFM is a compact general-purpose reader of retinal photographs, trained on 4.3 million pictures from a
London diabetic eye screening programme. Its authors test it strictly as it is, fitting only a simple
final step, and report 3-year heart attack and stroke prediction on UK Biobank without retraining.

**The paper is a preprint** and has not been peer reviewed.

## 1. Code reference

- **Repository:** https://github.com/ok1zjf/RFM
- **Version described here:** commit `b8c93228` (2026-10-08)
- **Most recent commit:** 2026-10
- **Training code included:** For the final classification step, yes. The pre-training code "is not yet included" (README)
- **Language and how it runs:** Python with PyTorch, or a published Docker image; `init.sh` fetches the weights and the public test sets

## 2. License

- **Code:** MIT
- **Model weights:** DINOv3 License — **not** MIT, because the model started from Meta's DINOv3 weights

## 3. Major publications by the authors

- Fajtl J, Welikala R, Shakespeare R, et al. *RFM: A Lightweight Retinal Foundation Model for
  Generalised Oculomics.* medRxiv 2026, preprint. DOI:
  [10.64898/2026.10.02.26362554](https://doi.org/10.64898/2026.10.02.26362554)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None. A feature vector of 1,536 numbers, taken from the ninth transformer block rather than the last
- **Input grid:** 336×336
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** the README's Backbones table and its feature-extraction example, `T.Resize(IMG_SIZE)`
- **Input expected:** A square crop of the retina: the example resizes the shorter side only, so a photograph that is not square would not reach 336×336
- **Preprocessing in the published code:** bicubic resize and normalisation, per the README's example

## 5. Architecture

- **Family:** Vision transformer, ViT-Base with patch size 16, starting from DINOv3
- **Parameters:** 64 million (abstract) — 4.8 times fewer than RETFound
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| North East London Diabetic Eye Screening Programme, 4.3 million photographs | Pre-training | Not used: pre-training needs no labels | Not applicable |

Not public. [IDRiD](../datasets/idrid.md) and [PAPILA](../datasets/papila.md) are among the repository's test sets, not its pre-training data.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://drive.google.com/uc?export=download&id=1YqWkop3vk4EajrdZ_KApsmg0QhGIhVVk (`rfm-1.3.pt`)
- **Format and size:** PyTorch `.pt`, size not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| Screening programme, internal | 3-year myocardial infarction, AUROC | 0.665 | medRxiv 2026 |
| UK Biobank, external | 3-year myocardial infarction, AUROC | 0.664 (0.610–0.718); 107 cases | medRxiv 2026 |
| Screening programme, internal | 3-year ischaemic stroke, AUROC | 0.677 | medRxiv 2026 |
| UK Biobank, external | 3-year ischaemic stroke, AUROC | 0.685 (0.635–0.736); 120 cases | medRxiv 2026 |
| UK Biobank | Systolic blood pressure, mean absolute error | 12.11 mmHg | medRxiv 2026 |

Unusually, the external results are no worse than the internal ones. Three things qualify them, all from
the preprint: cases and controls were matched one to one in number, unlike a real population; the
photographs behind the internal results were also used, unlabelled, for pre-training; and the authors
**chose which layer to read using other UK Biobank participants**, so that cohort is not wholly unseen.
RETFound's UK Biobank figures quoted beside them come from different participants.

**Compared with age, sex or a clinical risk score?** No such comparison was found in the preprint. Heart failure was not evaluated.

These are the authors' measurements, not this atlas's.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- The authors report that **which layer the numbers are read from** alone moves AUROC by up to 0.154.
  Two studies using the same model can therefore disagree for that reason only.
- The trained final steps in `released/` cover the public eye-disease test sets. No cardiovascular one
  was found in the README.

---

**Links and license last checked:** 2026-12-29
