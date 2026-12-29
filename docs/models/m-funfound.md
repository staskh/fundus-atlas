# M-FunFound

M-FunFound is a general-purpose reader of retinal photographs trained the older way: on photographs that
doctors had already marked normal or abnormal, rather than by filling in hidden parts. All of them come
from one health-check centre in Seoul.

## 1. Code reference

- **Repository:** https://github.com/Jang-Boa/Research-Foundation-Retina
- **Version described here:** commit `88ddf8e0` (2026-05-27)
- **Most recent commit:** 2026-05
- **Training code included:** No — an example notebook and the model definition only
- **Language and how it runs:** Python with PyTorch

## 2. License

- **Code:** **Contradictory.** The README says CC BY-NC 4.0; the LICENSE file says CC BY-NC-SA 4.0 by default, with some files under BSD 3-Clause. Both bar commercial use; only the second requires sharing alike
- **Model weights:** "The same license", per the README

## 3. Major publications by the authors

- Jang B, et al. *A Disease-Specific Foundation Model Using Over 100K Fundus Images: Release and
  Validation for Abnormality and Multi-Disease Classification on Downstream Tasks.* arXiv, 2024. DOI:
  [10.48550/arXiv.2408.08790](https://doi.org/10.48550/arXiv.2408.08790) — preprint. The README's own
  citation for the M-FunFound name is still a placeholder

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None as released for adaptation; it was trained to tell normal from abnormal
- **Input grid:** 512×512
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** the README's weights table
- **Input expected:** A colour fundus photograph
- **Preprocessing in the published code:** Unknown — not read

## 5. Architecture

- **Family:** ResNet-50, a convolutional network, starting from ImageNet weights
- **Parameters:** Unknown — not stated
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Seoul National University Hospital Gangnam Center: 113,645 photographs, 57,803 patients | Pre-training | Normal or abnormal, from the centre | Not established |

Not public. [FIVES](../datasets/fives.md) and two other public sets were used for testing only.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://drive.google.com/drive/folders/1wMPFan1d5EGaR64FjzMctmxLvXJMoU3D (`M-FunFound_512.pth`)
- **Format and size:** PyTorch `.pth`, size not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| — | — | No figure recorded here; the preprint evaluates abnormality and eye-disease classification | arXiv 2024 |

**Cardiovascular outcomes:** none tested in the text read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

- **The licence contradicts itself** (section 2). Open as of `88ddf8e0`.

## 11. Notes

- The preprint's abstract says 57,803 images; its body says 113,645 images of 57,803 patients. This page follows the body.

---

**Links and license last checked:** 2026-12-29
