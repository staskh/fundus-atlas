# REFUGE and REFUGE2

The Retinal Fundus Glaucoma Challenge — 1,200 photographs in its first edition and 2,000 in its
second, each with a glaucoma label, optic disc and cup masks and a fovea coordinate. It is the
disc-and-cup training set of record: the AutoMorph family's disc model and the Hugging Face
SegFormer both learned on it, so it is the reason most disc-and-cup results in this catalogue cannot
be evaluated on it.

Its other distinguishing feature is a **deliberate domain shift**: the training images come from one
camera and the test images from another, at a different resolution, on purpose.

## 1. What it is

- **Images:** REFUGE 1,200 — 400 training, 400 offline test, 400 online test, of which 10% are
  glaucomatous. REFUGE2 raises the total to 2,000 and **contains REFUGE's 1,200**.
- **Collected at:** Chinese clinical sites, published through the MICCAI challenge series.
- **Purpose:** to compare automated glaucoma screening and disc/cup segmentation on one dataset, with
  a camera change built in between training and test.

## 2. Provenance

Two editions, and the second contains the first.

### 2.1 REFUGE — the 2018 edition, 1,200 images

| | |
| --- | --- |
| Home | <https://refuge.grand-challenge.org/> |
| Download | **registration** — an account and joining the challenge. This is the organisers' distribution and the route whose agreement you actually accept |
| Citation | Orlando JI, Fu H, Barbosa Breda J, van Keer K, Bathula DR, Diaz-Pinto A, et al. *REFUGE Challenge: A unified framework for evaluating automated methods for glaucoma assessment from fundus photographs.* Medical Image Analysis 2020;59:101570. DOI: [10.1016/j.media.2019.101570](https://doi.org/10.1016/j.media.2019.101570) · [arXiv:1910.03667](https://arxiv.org/abs/1910.03667) |
| Licence | **Research and educational use** under the challenge terms. Not a Creative Commons grant; commercial use is not offered |
| Content | 1,200 JPEG images — 400 at 2124×2056 and 800 at 1634×1634 |
| Annotations | Supplies glaucoma labels, optic disc and cup masks, fovea coordinates |

### 2.2 REFUGE2 — the 2020 edition, 2,000 images

| | |
| --- | --- |
| Home | <https://refuge.grand-challenge.org/>, also on [IEEE DataPort](https://ieee-dataport.org/documents/refuge2-challenge-treasure-trove-multi-dimension-analysis-and-evaluation-glaucoma) |
| Download | **registration** on either route. A third-party Kaggle mirror at <https://www.kaggle.com/datasets/victorlemosml/refuge2> is the easiest (about 1.4 GB compressed, 4.2 GB unpacked) and its licence field reads `Unknown` |
| Citation | Fang H, Li F, Fu H, Sun X, Cao X, Lin F, et al. *REFUGE2 Challenge: A Treasure Trove for Multi-Dimension Analysis and Evaluation in Glaucoma Screening.* [arXiv:2202.08994](https://arxiv.org/abs/2202.08994) |
| Licence | Challenge terms, as above |
| Content | 2,000 images — the 1,200 above plus 800 on further devices |
| Annotations | Supplies the same label set on the added photographs |

**A mirror cannot grant rights the depositor never had.** The challenge terms bind whichever route
the files arrive by, so work built from the Kaggle copy inherits them exactly as if it had come from
the organisers. Read the agreement at download time.

### 2.3 How to fetch

```bash
uv run python -m datasets.refuge --archive ~/dataset/glaucoma-datasets.zip
uv run python -m datasets.fetch_disc_estimation --dataset refuge   # then, required
uv run python -m datasets.fetch_um_resolution --dataset refuge     # and the scale
```

**Where this atlas's copy comes from: the third-party Kaggle bundle
<https://www.kaggle.com/datasets/arnavjain1/glaucoma-datasets>, not the challenge's own distribution at
<https://refuge.grand-challenge.org/>, nor IEEE DataPort or the REFUGE2 Kaggle mirror in 2.2**,
none of which was used. Everything this atlas measures on REFUGE — the store, the disc estimates,
the inferred scales — is measured on that copy. `build.json` records the bundle's URL beside the path
of the archive built.

**This builds the 2018 edition only — REFUGE's 1,200, not REFUGE2's 2,000** — because the bundle,
which also carries [ORIGA](origa.md) and [G1020](g1020.md), holds the first edition alone. The fetcher never downloads: the bundle
needs an account, so it must be obtained by hand and handed over with `--archive`. The challenge
terms still apply (above).

- **Reads:** the bundle as downloaded, about 6 GB, **where it lies** — it is not unpacked.
- **Builds:** all 1,200 photographs — `train`, `val` and `test`, 400 each, keyed `train_g0001`,
  `val_v0001`, `test_t0001` — each with its field-of-view mask and the consensus disc and cup
  contours, in `crop/`. A split whose `index.json` is missing stops the build.
- **The masks read are the challenge's own**, `gts/*.bmp` in the organisers' encoding: 255 outside
  the disc, 128 the rim, 0 the cup, so the disc is 0 and 128 together. The bundle's `Masks/*.png`
  re-encodes the same pixels as 0, 1 and 2 and is not read.
- **Subsets are the cameras:** `visucam500` for `train` (2124×2056) and `cr2` for `val` and `test`
  (1634×1634). The split column keeps the bundle's three split names.
- **Labels:** `disease` is `glaucoma` or `normal` from each split's `index.json` — 40 and 360 in
  `train`, the same in `val` — and **empty for all 400 of `test`**, whose index in this bundle gives
  sizes only.
- **Extra columns:** `fovea_x` and `fovea_y`, the fovea from `index.json`, in the **published
  photograph's** pixels — subtract `crop_x0` and `crop_y0` to reach the crop. Empty for `test`.
- **Not built:** everything in the bundle that is not REFUGE — including a `models` folder of
  somebody's weights — and the uploader's `Images_Cropped`, `Masks_Cropped`, `Images_Square`,
  `Masks_Square` and `train/illustrations`.
- **Kept at their frame:** the 800 Canon photographs are square and already cropped to the field, so
  the store keeps them as they are (`fetch-dataset` skill, section 9.1).
- **Scale:** none is published, so `fetch_um_resolution` is a required follow-on (section 3).

## 3. The images

Three subcollections, by camera. The split is the domain shift, not an accident of collection.

### 3.1 REFUGE training set — 400 images

| | |
| --- | --- |
| Resolution (pixels) | 2124×2056, JPEG |
| Microns per pixel | Not published. **Inferred: 5.872 µm/px** — the median of 400 optic discs estimated one per photograph ([evidence](../../results/um_resolution/refuge.json)). The disc model that measured them **trained on REFUGE** (section 6), so these discs are in-sample for it — likely more accurate than elsewhere, not less. Good to roughly a tenth (§9 of the `fetch-um-resolution` skill); a camera scale, not a per-eye calibration |
| Camera | Zeiss Visucam 500 |
| Field of view | Not stated by the authors |
| Centring | Posterior pole — both macula and disc visible |
| Modality | Colour fundus photography |

### 3.2 REFUGE offline and online test sets — 800 images

| | |
| --- | --- |
| Resolution (pixels) | 1634×1634, JPEG |
| Microns per pixel | Not published. **Inferred: 7.747 µm/px** — the median of 800 optic discs estimated one per photograph, validation and test together ([evidence](../../results/um_resolution/refuge.json)); in-sample for the disc model, as above. Good to roughly a tenth; a camera scale, not a per-eye calibration |
| Camera | Canon CR-2 |
| Field of view | Not stated |
| Centring | Posterior pole |
| Modality | Colour fundus photography |

### 3.3 REFUGE2 additions — 800 images

| | |
| --- | --- |
| Resolution (pixels) | Varies by device |
| Microns per pixel | Unknown |
| Camera | Topcon and Kowa devices, added in the second edition |
| Field of view | Not stated |
| Centring | Posterior pole |
| Modality | Colour fundus photography |

## 4. Annotations

| Annotation | Readers | Drawn at | Notes |
| --- | --- | --- | --- |
| Optic disc | Consensus of a panel of ophthalmologists | Native | Masks |
| Optic cup | Consensus | Native | Masks |
| Disease | One label per eye | — | Glaucoma yes/no; about 10% glaucomatous in REFUGE |
| Fovea | — | Native | Coordinate per image |

## 5. Inheritance

- **Reuses images from:** No shared images established — REFUGE is an original collection.
- **Its images are reused by:** **REFUGE2 contains all 1,200 REFUGE photographs.** A number quoted
  on "REFUGE2" is partly a number on REFUGE. The two editions are catalogued together here for that
  reason.

## 6. Use as a benchmark

- **Catalogued models trained on these images:**
  [AutoMorph's disc-and-cup model](../models/automorph-disc-cup.md) (REFUGE's 800, with [GAMMA](gamma.md)), the
  [Hugging Face SegFormer](../models/segformer-disc-cup.md) (fine-tuned on REFUGE), and
  [BEAL](../models/beal.md) and [ISFA](../models/isfa.md), both of which use REFUGE as their
  **labelled source domain** for domain adaptation; and [VascX disc](../models/vascx-disc.md) and [VascX fovea](../models/vascx-fovea.md), which train on REFUGE2's
  2,000 (VascX paper, Table 1). **REFUGE cannot fairly evaluate any of those six.** [G1020](g1020.md) is the practical
  alternative; [PAPILA](papila.md) is too, except for VascX's disc model, which trained on it.
  **Foundation models:** [RetiZero](../models/retizero.md) was pre-trained on these photographs, so
  a result here is not held out for it, nor for a model built on it.
- **Below a model's measuring grid:** No.
- **What it can answer:** how a disc/cup method behaves across a camera change, which is the
  challenge's own design. Not generalisation for the models above.

## 7. Known defects

- **Editions are routinely confused.** Some mirrors labelled `refuge2` contain REFUGE's 1,200 rather
  than the full 2,000; check the count before assuming which edition you have.
- Kaggle's mirror carries no data dictionary and an `Unknown` licence field.
- **The glaucoma-datasets bundle carries no test labels.** *Our finding, 2026-11-10:* its
  `test/index.json` lists the 400 test photographs with their sizes and nothing else, though the
  test masks are present. A test-set glaucoma score cannot be computed from that copy.

## 8. Notes

- The training-versus-test camera split makes REFUGE unusually honest as a challenge and unusually
  awkward as a training set: a model trained only on its 400 Zeiss images has seen one camera.

---

**Links, licence and access last checked:** 2026-11-10
