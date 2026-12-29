# ViLReF

ViLReF matches a retinal photograph to a written clinical report, in **Chinese**. Its contribution is in how
it learned: two patients with the same diagnosis are not treated as a mismatch merely because their reports
are worded differently.

## 1. Code reference

- **Repository:** https://github.com/T6Yang/ViLReF
- **Version described here:** commit `22bba26b` (2026-08-02)
- **Most recent commit:** 2026-08
- **Training code included:** Yes per the README, though the `train.sh` it names was not at the top level of the repository
- **Language and how it runs:** Python with PyTorch 1.13; `load_model.sh`

## 2. License

- **Code:** **None stated** — no LICENSE file
- **Model weights:** **None stated**

## 3. Major publications by the authors

- Yang S, Du J, Guo J, et al. *ViLReF: An Expert Knowledge Enabled Vision-Language Retinal Foundation
  Model.* arXiv, 2024. DOI: [10.48550/arXiv.2408.10894](https://doi.org/10.48550/arXiv.2408.10894) —
  no journal version was established

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None fixed. A similarity between photograph and text, or a feature vector of 512 numbers
- **Input grid:** 224×224
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `"input_resolution": 224` in `ViLReF/clip/utils.py`
- **Input expected:** A retinal photograph; text in Chinese
- **Preprocessing in the published code:** resize and normalisation

## 5. Architecture

- **Family:** Two versions: ViT-Base with patch size 16, and ResNet-50, each with a Chinese RoBERTa text model
- **Parameters:** Unknown — not stated
- **Single model or ensemble:** Single model per version

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Beijing Tongren Hospital: 451,956 photographs with reports | Pre-training | Routine clinical reports | Not applicable |

No public dataset is used for pre-training, so every dataset catalogued here is held out as far as the paper says.

## 7. Weights

- **Publicly available:** Yes
- **Download URL:** [ViT version](https://drive.google.com/file/d/13YY2Qto4Xzx-gcOJB1kLdp1pqfjZEnxA/view),
  [ResNet-50 version](https://drive.google.com/file/d/1xNCNJl_XWsXCgUiMN9O7xaxQ5hop8H2N/view)
- **Format and size:** PyTorch, sizes not recorded
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| RFMiD, Messidor, [FIVES](../datasets/fives.md) | Eye-disease classification | Reported in the preprint; no figure recorded here | arXiv 2024 |

**Cardiovascular outcomes:** none tested in the text read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- [RET-CLIP](ret-clip.md) draws on the same hospital, so the two are not independent evidence.

---

**Links and license last checked:** 2026-12-29
