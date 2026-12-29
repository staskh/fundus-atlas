# FLAIR

FLAIR matches a retinal photograph to a **written phrase**. Given a picture and a list of descriptions —
"macular hole", "glaucoma", "normal" — it says which fits best, with no further training. It learned from
public collections whose labels were rewritten as short clinical descriptions.

## 1. Code reference

- **Repository:** https://github.com/jusiro/FLAIR
- **Version described here:** commit `d6652d53` (2025-11-27)
- **Most recent commit:** 2025-11
- **Training code included:** Yes, in this repository — `main_pretrain.py`
- **Language and how it runs:** Python; `pip install git+https://github.com/jusiro/FLAIR.git`, then a few lines

## 2. License

- **Code:** Apache-2.0
- **Model weights:** Apache-2.0, stated for the weights too

## 3. Major publications by the authors

- Silva-Rodríguez J, Chakor H, Kobbi R, Dolz J, Ben Ayed I. *A Foundation Language-Image Model of the
  Retina (FLAIR): encoding expert knowledge in text supervision.* Medical Image Analysis
  2025;99:103357. DOI: [10.1016/j.media.2024.103357](https://doi.org/10.1016/j.media.2024.103357) ·
  preprint [arXiv:2308.07898](https://arxiv.org/abs/2308.07898)

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None fixed. A similarity between the photograph and each phrase supplied, or a feature vector of 512 numbers
- **Input grid:** 512×512: the longer side is scaled to 512 and the rest **padded**, so proportions are kept
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `image_size=512` and `preprocess_image` in `flair/modeling/model.py`
- **Input expected:** A colour fundus photograph and a list of phrases in English
- **Preprocessing in the published code:** scale to 0–1, resize, pad. No field-of-view crop

## 5. Architecture

- **Family:** ResNet-50 for the image and BioClinicalBERT for the text
- **Parameters:** 133 million in the released file, both halves together
- **Single model or ensemble:** Single model

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Kaggle EyePACS, the collection behind [EyeQ](../datasets/eyeq.md) | Pre-training | Labels turned into descriptions | No |
| [BRSET](../datasets/brset.md) | Pre-training | Labels turned into descriptions | No |
| [IDRiD](../datasets/idrid.md) | Pre-training | Labels turned into descriptions | No |
| [PAPILA](../datasets/papila.md) | Pre-training | Labels turned into descriptions | No |
| [STARE](../datasets/stare.md) | Pre-training | Labels turned into descriptions | No |
| [ARIA](../datasets/aria-dataset.md) | Pre-training | Labels turned into descriptions | No |
| [Drishti-GS](../datasets/drishti-gs.md) | Pre-training | Labels turned into descriptions | No |
| [G1020](../datasets/g1020.md) | Pre-training | Labels turned into descriptions | No |
| [HRF](../datasets/hrf.md) | Pre-training | Labels turned into descriptions | No |
| [ORIGA](../datasets/origa.md) | Pre-training | Labels turned into descriptions | No |
| [Chákṣu](../datasets/chaksu.md) | Pre-training | Labels turned into descriptions | No |
| Twenty further public collections, AIROGS and DDR among them | Pre-training | Labels turned into descriptions | No |
| Messidor-2, [FIVES](../datasets/fives.md), [REFUGE](../datasets/refuge.md) | **Test only** | Their authors | Yes: absent from the training list |

**The paper assembled 38 collections and 288,307 photographs, but did not train on all of them.** The rows
above are read from the default `--datasets` list in `main_pretrain.py`, which leaves out Messidor-2, FIVES
and REFUGE — the paper's test sets. DeepDRiD is assembled but also absent from that list. The ten
catalogued sets above, and EyeQ's photographs, are not held out.

## 7. Weights

- **Publicly available:** Yes, no registration
- **Download URL:** https://huggingface.co/jusiro2/FLAIR
- **Format and size:** safetensors, 533 MB
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| Messidor-2, no adaptation | Diabetic retinopathy grade, average class accuracy | 0.604 | arXiv preprint, Table 3 |
| [FIVES](../datasets/fives.md), no adaptation | Four conditions, average class accuracy | 0.735 | arXiv preprint, Table 3 |
| [REFUGE](../datasets/refuge.md), no adaptation | Glaucoma, AUROC | 0.920 | arXiv preprint, Table 3 |

**Cardiovascular outcomes:** none tested in the text read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

- **HEI-MED is listed but apparently unused.** The README names it among the training collections; it is
  absent from the default list in `main_pretrain.py` at `d6652d53`. Reported upstream as
  [issue 17](https://github.com/jusiro/FLAIR/issues/17), open.

## 11. Notes

- Results without adaptation depend on how the phrase is worded.
- [KeepFIT](keepfit.md) trains on nearly the same collections, so the two agreeing is not independent evidence.

---

**Links and license last checked:** 2026-12-29
