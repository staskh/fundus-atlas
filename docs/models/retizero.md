# RetiZero

RetiZero matches a retinal photograph to a **disease name**, across more than 400 conditions, many of them
rare. It is built on [RETFound](retfound.md): that model is kept frozen and small adjustable parts are
added, then trained on photographs paired with text from public collections, journal articles and the web.

## 1. Code reference

- **Repository:** https://github.com/LooKing9218/RetiZero
- **Version described here:** commit `d72aadc6` (2025-07-09)
- **Most recent commit:** 2025-07
- **Training code included:** Yes, in this repository — `main_pretrain.py`
- **Language and how it runs:** Python 3.8; `Zeroshot.py` and `ImageRetrieval.py`

## 2. License

- **Code:** **None stated** — no LICENSE file
- **Model weights:** **None stated**. It contains RETFound's weights, which are CC BY-NC 4.0

## 3. Major publications by the authors

- Wang M, Lin T, Lin A, et al. *Enhancing diagnostic accuracy in rare and common fundus diseases with a
  knowledge-rich vision-language model.* Nature Communications 2025;16:5528. DOI:
  [10.1038/s41467-025-60577-9](https://doi.org/10.1038/s41467-025-60577-9)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None fixed. A similarity between the photograph and each phrase supplied, or a feature vector
- **Input grid:** 224×224, resized with aspect ratio ignored
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `transforms.Resize((224, 224))` in `iden_modules/modeling/model.py`. An `image_size=512` argument in the same file is not what that step uses
- **Input expected:** A colour fundus photograph and a list of disease names
- **Preprocessing in the published code:** resize and ImageNet mean and standard deviation

## 5. Architecture

- **Family:** RETFound's ViT-Large, frozen, with low-rank adapters; BioClinicalBERT for the text
- **Parameters:** Unknown — not stated
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Kaggle EyePACS, the collection behind [EyeQ](../datasets/eyeq.md) | Pre-training | Existing labels | No |
| [Messidor](../datasets/messidor.md) | Pre-training | Existing labels | No |
| [IDRiD](../datasets/idrid.md) | Pre-training | Existing labels | No |
| [DeepDRiD](../datasets/deepdrid.md) | Pre-training | Existing labels | No |
| [FIVES](../datasets/fives.md) | Pre-training | Existing labels | No |
| [G1020](../datasets/g1020.md) | Pre-training | Existing labels | No |
| [REFUGE](../datasets/refuge.md) | Pre-training | Existing labels | No |
| [ORIGA](../datasets/origa.md) | Pre-training | Existing labels | No |
| Other public collections, journal figures and online images | Pre-training | Existing labels and captions | No |

341,896 image–text pairs, by the paper's count. The names above are from its data-availability statement. It also inherits everything RETFound was pre-trained on.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** https://drive.google.com/file/d/14bMmnefO73_NL1Xc4x0A5qFNbuI7GqKM/view
- **Format and size:** PyTorch `.pth`, size not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| EYE-52, 7,007 photographs, 52 conditions | Right answer first / in the first five, no adaptation | 0.360 / 0.756 | Nat Commun 2025 |
| EYE-52 | Similar-image retrieval, first five | 0.886 | Nat Commun 2025 |

**Cardiovascular outcomes:** none tested in the text read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- The authors report that its first answer was less accurate than their ophthalmologists', and its first five more accurate than most of them.

---

**Links and license last checked:** 2026-12-29
