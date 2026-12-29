# DINORET

DINORET takes a general-purpose vision model trained on everyday pictures and teaches it retinal
photographs, while trying not to lose what it already knew. Three variants are released, differing in how
much of the original model was allowed to change.

## 1. Code reference

- **Repository:** https://github.com/cm090999/dinoret
- **Version described here:** commit `c5c909c9` (2025-06-10)
- **Most recent commit:** 2025-06
- **Training code included:** Fine-tuning code, yes, in this repository. Pre-training follows Meta's DINOv2 code, per the README
- **Language and how it runs:** Python with PyTorch; `main_finetune.py`

## 2. License

- **Code:** CC BY-NC 4.0 — **non-commercial**
- **Model weights:** CC BY-NC 4.0 (Hugging Face record)

## 3. Major publications by the authors

- Zoellin J, Merk C, Buob M, et al. *Block Expanded DINORET: Adapting Natural Domain Foundation Models
  for Retinal Imaging Without Catastrophic Forgetting.* arXiv, 2024. DOI:
  [10.48550/arXiv.2409.17332](https://doi.org/10.48550/arXiv.2409.17332) — preprint

## 4. What it produces

- **Purpose:** `foundation`
- **Output classes:** None. A feature vector
- **Input grid:** 224×224, resized with aspect ratio ignored
- **Output grid:** Not applicable — a feature vector, no mask
- **Grid set in:** `args.input_size` in `util/datasets.py`; 224 is stated in the paper, section 2.3
- **Input expected:** A photograph cropped to the round retina; the authors used [AutoMorph](../projects/automorph.md)
- **Preprocessing in the published code:** bicubic resize and normalisation

## 5. Architecture

- **Family:** Vision transformer, DINOv2 ViT-Base with patch size 14. BE-DINORET adds new blocks and trains only those
- **Parameters:** 86.5 million for the base model; the expanded variant is larger
- **Single model or ensemble:** Single model per variant

## 6. Training data

| Dataset | Role | Annotations by | Split stated |
| --- | --- | --- | --- |
| Kaggle EyePACS, the collection behind [EyeQ](../datasets/eyeq.md) | Pre-training | Not used: pre-training needs no labels | Not applicable |
| DDR | Pre-training | Not used: pre-training needs no labels | Not applicable |
| AIROGS | Pre-training | Not used: pre-training needs no labels | Not applicable |

203,817 photographs in all, 156,074 after AutoMorph's quality grader removed the poor ones. [EyeQ](../datasets/eyeq.md) is therefore not held out.

## 7. Weights

- **Publicly available:** Yes, but each request is approved by hand on Hugging Face
- **Download URL:** https://huggingface.co/cmerk/dinoret — `dinoret.pth`, `bedinoret.pth`, `loradinoret.pth`
- **Format and size:** PyTorch `.pth`
- **Files in an ensemble:** Not applicable — one file per checkpoint

## 8. Performance as reported by the authors

| Dataset | Metric | Value | Reported in |
| --- | --- | --- | --- |
| APTOS, [IDRiD](../datasets/idrid.md), Messidor, [PAPILA](../datasets/papila.md) | Diabetic retinopathy and glaucoma, against RETFound and DINOv2 | BE-DINORET best overall; no single figure recorded here | arXiv 2024 |

**Cardiovascular outcomes:** none tested in the text read.

These are the authors' measurements. This atlas has not run this model.

## 9. Used by

| Project | How it is used | Weights |
| --- | --- | --- |
| — | No catalogued project runs this model | — |

## 10. Known defects

None recorded as of 2026-12-29. That is an absence of findings, not a clean bill of health.

## 11. Notes

- Its authors chose the quality filter that this atlas benchmarks as the [AutoMorph quality grader](automorph-quality-grader.md), so that grader's mistakes shaped what the model learned from.

---

**Links and license last checked:** 2026-12-29
