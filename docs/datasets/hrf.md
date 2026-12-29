# HRF (High-Resolution Fundus)

45 photographs at 3504×2336 — fifteen healthy, fifteen glaucomatous and fifteen with diabetic
retinopathy — and the most heavily re-annotated small dataset in this catalogue. Three separate
groups have published annotations on the *same* 45 images: the original vessel gold standard and
optic disc centres, an artery/vein reference standard, and a later release adding optic disc and cup
contours. That makes it one dataset with three papers, three downloads and three licence positions,
which is why sections 2 to 4 below are split per layer.

## 1. What it is

- **Images:** 45 — 15 healthy, 15 glaucoma, 15 diabetic retinopathy.
- **Collected at:** Friedrich-Alexander University Erlangen-Nürnberg, Germany.
- **Purpose:** a high-resolution vessel-segmentation benchmark, published with a robust vessel
  segmentation method.

## 2. Provenance

Three provenances over one set of 45 photographs — the clearest case in this catalogue of why this
section repeats.

### 2.1 HRF — images, vessel gold standard, disc centres

| | |
| --- | --- |
| Home | <https://www5.cs.fau.de/research/data/fundus-images/> |
| Download | **direct, no registration** — `all.zip`, about 76 MB. The two experts' disc centres are a **separate 14 KB spreadsheet** listed well below the archives on the same page, in a legacy `.xls` format that modern spreadsheet libraries cannot read |
| Citation | Budai A, Bock R, Maier A, Hornegger J, Michelson G. *Robust Vessel Segmentation in Fundus Images.* International Journal of Biomedical Imaging 2013;2013:154860. DOI: [10.1155/2013/154860](https://doi.org/10.1155/2013/154860) |
| Licence | **CC BY 4.0** |
| Content | 45 images at 3504×2336 |
| Annotations | Supplies the photographs, a manual vessel gold standard, field-of-view masks, and **two independent experts' optic disc centres and diameters** |

### 2.2 HRF-AV — artery/vein reference standard

| | |
| --- | --- |
| Home | <https://github.com/rubenhx/av-segmentation> — the labels are in `HRF_AV_GT/`, about 7.6 MB |
| Download | **direct, no registration** — 45 PNGs from that repository |
| Citation | Hemelings R, Elen B, Stalmans I, Van Keer K, De Boever P, Blaschko MB. *Artery-vein segmentation in fundus images using a fully convolutional network.* Computerized Medical Imaging and Graphics 2019;76:101636. DOI: [10.1016/j.compmedimag.2019.05.004](https://doi.org/10.1016/j.compmedimag.2019.05.004) |
| Licence | **Not stated.** The repository carries no licence file. It is publicly downloadable and widely used, which is not the same as licensed — ask the authors before redistributing |
| Content | The same 45 photographs |
| Annotations | Supplies arteries and veins as separate classes. **This is the layer the artery/vein models in this catalogue train on** |

### 2.3 HRF-Seg+ — optic disc and cup contours

| | |
| --- | --- |
| Home | <https://zenodo.org/records/16744782> — DOI [10.5281/zenodo.16744782](https://doi.org/10.5281/zenodo.16744782) |
| Download | **direct, no registration** — `HRF-Seg+.zip`, about 3.4 MB |
| Citation | Kako N. *HRF-Seg+: A Multi-Structure Annotated Fundus Image Dataset with Optic Disc, Cup, Vessels, Alpha and Beta Zones.* Zenodo, 2025. DOI: [10.5281/zenodo.16744782](https://doi.org/10.5281/zenodo.16744782) |
| Licence | **CC BY 4.0**, stated on the Zenodo record and in the archive's own `README.txt` |
| Content | All 45 of the same photographs, each as a **500×500 crop round the optic nerve head**, at the photograph's own scale |
| Annotations | Supplies optic **disc and cup masks** — HRF itself gives only a disc centre — on that crop, plus a vessel mask and peripapillary alpha and beta zones. Disc on all 45; cup on 40 |

**One annotation, no inter-observer data.** The release names a single creator, says the masks were
"manually created by the authors" and "reviewed by experts", and does not say who drew which.

**The masks are not the size of the photograph.** Each is a 500×500 square round the nerve head,
published beside the same square cut from the photograph (`Folder_6_Original_Images`). The release
does not say where in the photograph each square was taken; the fetcher recovers it (section 2.5).

### 2.4 VC-Net — a secondary copy of the HRF-AV labels

| | |
| --- | --- |
| Home | <https://github.com/yiyg510/VC-Net/tree/master/data> — the HRF copies are in `data/HRF_AV/` |
| Download | **direct, no registration** — 45 photographs with their labels, as `0.png` … `29.png` under `test/` and `0.png` … `14.png` under `training/` |
| Citation | Hu J, Wang H, Cao Z, Wu G, Jonas JB, Wang YX, Zhang J. *Automatic Artery/Vein Classification Using a Vessel-Constraint Network for Multicenter Fundus Images.* Frontiers in Cell and Developmental Biology 2021;9:659941. DOI: [10.3389/fcell.2021.659941](https://doi.org/10.3389/fcell.2021.659941) — cite the sources in 2.1 and 2.2 as well, since the data is theirs |
| Licence | **None stated, and none inherited.** The VC-Net repository carries no licence file at all. A copy cannot grant terms its source did not: HRF's photographs remain CC BY 4.0, and the HRF-AV labels remain unlicensed |
| Content | The same 45 photographs at 3504×2336, split 15 training / 30 test, renamed by index |
| Annotations | Artery/vein labels, a vessel layer, and field-of-view masks |

**These are the section 2.2 labels, byte for byte.** *Our finding, 2026-09-19:* four VC-Net labels
were compared pixel-by-pixel against every file in `HRF_AV_GT/`, and each matched exactly one of
them — `data/HRF_AV/test/label/0.png` is `07_g_AVmanual.png`, `1.png` is `13_dr_AVmanual.png`,
`5.png` is `09_h_AVmanual.png`, `12.png` is `15_dr_AVmanual.png`. The copy renames and re-splits;
it does not re-annotate.

**Its `vessel/` layer is derived, and is not HRF's gold standard.** *Our finding, 2026-09-19:* in
each file checked it is exactly the union of the artery and vein classes of the label beside it,
while HRF's own hand-drawn vessel standard (section 2.1) differs from that union by about 0.004% of
pixels. Anyone training on this copy's vessel layer is training on the artery/vein drawing, not on
the vessel drawing.

**Use it only as a fallback.** It is worth recording because it is a direct download of an
annotation whose own repository is the primary source, but the sections above are where both halves
of this dataset should come from.

### 2.5 How to fetch

```bash
uv run python -m datasets.hrf                      # downloads and builds the crop
uv run python -m datasets.fetch_disc_estimation --dataset hrf
uv run python -m datasets.fetch_um_resolution --dataset hrf
```

Three downloads, all unattended: `all.zip` (76 MB) from Erlangen, the `HRF_AV_GT/` folder of
`github.com/rubenhx/av-segmentation` at a pinned commit, and `HRF-Seg+.zip` (3.4 MB) from Zenodo,
checked against a recorded checksum. It builds 45 photographs at 3504×2336 with four maps at native
resolution — `vessels` (HRF's own hand-drawn gold standard), `artery`, `vein`, and the published
field-of-view mask, which is why `fov_source` reads `mask` rather than `detected` — and the optic
disc and cup as outlines in `crop/contours/<key>.csv`, reader `hrf_seg_plus`. The disease is taken
from the filename: 15 `_dr`, 15 `_g`, 15 `_h`.

**The artery/vein layer is optional and unlicensed.** Its repository carries no licence file at all,
so a build without it still produces the vessel dataset HRF published; publicly downloadable is not
the same as licensed, and redistributing those maps needs the authors' word.

**How the disc and cup are placed.** HRF-Seg+ draws on a 500×500 crop and does not say where the
crop came from, so the fetcher finds the published crop in the photograph by template matching, at
native scale, traces each mask in the crop, and moves the outline by where the crop was found. The
manifest records the result in three columns of its own:

| Column | Meaning |
| --- | --- |
| `roi_x0`, `roi_y0` | Where HRF-Seg+'s crop sits in the photograph, in raw pixels |
| `roi_match` | How well the crop was found: 1.0 is exact, below 0.9 is refused and the outlines are left out |

Every one of the 45 crops is found at a match of 0.995 or better. The masks are a colour painted on
white, and a pixel counts as disc or cup when it is nearer the paint than the paper. Five cup masks
are blank, so those photographs get a disc and a note in place of a cup (section 7). The archive's
vessel, alpha/beta-zone and merged masks are not built: HRF's own vessel standard is already in
the store, and the store has no place for peripapillary zones. The original release's disc-centre
spreadsheet is not fetched either.

The HRF-AV and HRF-Seg+ layers are both optional: a build without either still produces what
HRF itself published. A store built before HRF-Seg+ was added gains its outlines only with
`--force`.

The authors publish no microns-per-pixel scale. They state a 45° field, so the store derives one per
photograph from each frame's own fitted field; the second command then measures a second figure from
the optic disc, and the two disagree by 15% (section 7).

## 3. The images

| | |
| --- | --- |
| Resolution (pixels) | 3504×2336 — the largest in this catalogue |
| Microns per pixel | Not published, and **two derivations disagree**: 4.130 µm/px from the stated 45° field, 4.740 from the median optic disc ([evidence](../../results/um_resolution/hrf.json)). The manifest carries the disc figure. Section 7 |
| Camera | Canon CR-1, non-mydriatic |
| Field of view | 45° |
| Centring | Mixed |
| Modality | Colour fundus photography |

## 4. Annotations

| Annotation | Readers | Drawn at | Notes |
| --- | --- | --- | --- |
| Vessels | One gold standard | Native | From the original release |
| Artery/vein | One | Native | HRF-AV, section 2.2. Three classes — artery, vein, **crossing** — but the crossing class is applied inconsistently; see section 7 |
| Optic disc centre | **Two independent experts**, kept separate | Native | Centre and diameter, not a contour |
| Optic disc and cup contours | One | Native scale, on a 500×500 crop round the nerve head | HRF-Seg+: disc on all 45 images, cup on 40 |
| Disease | One label per eye | — | Healthy / glaucoma / diabetic retinopathy, 15 each |
| Field-of-view mask | — | Native | Supplied per image |
| Optic disc and field of view, by [OCULAR](../projects/ocularnet.md) | OCULAR's authors | Disc on OCULAR's 1024×1024 crop of the field; field-of-view mask at native | Released where the dataset lacked them, as a Google Drive folder that asks for a Google sign-in (checked 2026-10-12) — not openly downloadable, and no licence stated |

The two experts' disc centres are the useful rarity here: they sit a median of about 10 pixels apart
on a disc roughly 379 pixels across — under 3% of a disc diameter — which gives a human agreement
figure to read automated disc results against, rather than assuming one.

## 5. Inheritance

- **Reuses images from:** No shared images established — HRF is an original collection.
- **Its images are reused by:** HRF-AV and HRF-Seg+ annotate these same 45 photographs and are
  documented here as layers rather than as separate datasets. Both are widely cited under their own
  names, so a paper listing "HRF and HRF-AV" as two training sets has one camera's worth of images.

## 6. Use as a benchmark

- **Catalogued models trained on these images:** [SEGAN vessel segmenter](../models/segan-vessel.md)
  (as part of `ALL-SIX`), [BF-Net](../models/bf-net.md) and [Big W-Net](../models/big-wnet.md) (via
  HRF-AV), [LWNet](../models/lwnet.md), [OCULARNet](../models/ocularnet.md) and
  [OCULARNet-nano](../models/ocularnet-nano.md), [VascX vessels](../models/vascx-vessels.md) and [VascX artery/vein](../models/vascx-artery-vein.md) (via HRF-AV) (VascX paper, Table 1), and [LUNet](../models/lunet.md) uses a cropped HRF
  as external test data. **A score on HRF is in-sample for almost every vessel and artery/vein model
  in this catalogue.**
  **Foundation models:** [FLAIR](../models/flair.md), [KeepFIT](../models/keepfit.md) and
  [UrFound](../models/urfound.md) were pre-trained on these photographs, so a result here is not
  held out for them, nor for a model built on them.
- **Below a model's measuring grid:** No — far above it, so it is downsampled heavily before
  measurement.
- **What it can answer:** what human disagreement on the optic disc looks like; how a model behaves
  at high resolution. It cannot answer generalisation for any of the models above.

## 7. Known defects

- **The artery/vein map is HRF's own vessel tracing, recoloured.** *Our finding, 2026-09-17:* the
  union of HRF-AV's artery and vein masks differs from HRF's hand-drawn vessel gold standard by
  **1,190 pixels across all 45 photographs — 0.004%**, and by at most 0.049% on any one of them.
  The second group contributed the **classification**, not the segmentation. A model scored against
  both the vessel gold standard and the artery/vein maps has therefore been scored against one
  tracing twice, and the two numbers are not independent evidence.
- **The two available scales disagree by about a seventh.** *Our finding:* the stated 45° field
  gives 4.130 µm/px; the median optic disc gives 4.740. Under the first, HRF's median disc measures
  1,568 µm rather than the 1,800 µm the disc method assumes; under the second, its field spans 52°
  rather than the stated 45°. Nothing here settles which is wrong — both are this repository's
  derivations, the 300 µm-per-degree constant is an approximation, and a camera's quoted angle need
  not be the angle subtended at the retina. It is the widest disagreement between the two methods in
  this catalogue, against 0.6% on [PAPILA](papila.md) and 12–13% on [G1020](g1020.md) — where
  the error runs the other way, its discs reading larger than 1.8 mm under its own stated 45°.
- **About a quarter of the arteriovenous crossings are not marked as crossings, and each unmarked
  one is a gap in whichever vessel the annotator did not paint through.** *Our finding, 2026-10-04.*
  HRF-AV uses three colours and nothing else — red artery, blue vein, and **green for a crossing**,
  the last being 2.4% of the drawn pixels on `01_h`. Where green is used, the crossing is recorded
  properly and this store writes it into both masks. Where it is not, the annotator has carried one
  vessel straight through and **stopped the other at the edge of it**, so that vessel arrives with a
  hole in the middle and two free ends facing each other across the vessel that crossed it.

  Counting a gap as two skeleton endpoints within 30 px facing one another with the *other* class
  filling the space between — a shape nothing but a crossing produces — across all 45 photographs:

  | | Marked green | Left as a gap | Share marked |
  | --- | --- | --- | --- |
  | All 45 | 2,513 | 763 | **77%** |
  | Diabetic retinopathy, 15 | 1,033 | 118 | 90% |
  | Healthy, 15 | 697 | 242 | 74% |
  | Glaucoma, 15 | 783 | 403 | 66% |

  **The inconsistency between photographs is the worse half of this.** The median photograph has
  93% of its crossings marked, but the range runs from **8% to 100%**, and on **10 of the 45 most
  crossings are unmarked**. `01_h` is one of those: 13 crossings marked against 43 left as gaps.
  Six of its gaps were inspected against the photograph and every one is a plain crossing with no
  green on it.

  Two consequences, and the second is the one that bites. **A model is penalised for being right**:
  one that carries a vessel through a crossing has painted pixels the reference calls the other
  class, scoring false positives on exactly the pixels a careful reader would also have painted.
  And **anything built on vessel continuity is measured on fragments** — a long artery crossed
  three times is three or four pieces in this reference, so per-vessel lengths, endpoint counts and
  per-vessel tortuosity computed from HRF-AV are not measuring whole vessels. See
  [vessel tracing](../biomarkers/vessel-tracing.md) §3.2.1 for what no tracer does about a gap.

  The counts above are approximate in one direction: the detector finds a gap only where both free
  ends survive skeletonisation and sit within 30 px, so a wide vessel crossed by a wide one may be
  missed. Read 763 as a floor.

- **Three of the 45 artery/vein maps were saved with anti-aliased strokes** — `11_h`, `12_h` and
  `13_h` — carrying 3,133 stray pixels between them, 0.013% of that layer, in blends and greys. The
  fetcher reads each as the ramp it lies nearest, so a blend goes to its own colour and a grey to
  the background.

- The disc-centre spreadsheet is easy to miss on the download page and is in a format that requires
  a legacy reader.
- The disc **centre** from the original release and the disc **contour** from HRF-Seg+ do not always
  agree; anyone using both should measure the offset rather than assume they coincide.

- **HRF-Seg+ has no cup on five photographs.** *Our finding, 2026-11-19:* the cup masks for
  `04_dr`, `06_dr`, `09_dr`, `14_dr` and `15_dr` are blank white, although each has a disc mask.
  All five are diabetic-retinopathy eyes; the release does not say whether the cup was judged
  absent or simply not drawn. The disc is on all 45, so "40 of 45" applies to the cup only.

- **HRF-Seg+'s disc masks are anti-aliased; its cup masks are not.** *Our finding, 2026-11-19:*
  39 of the 45 disc masks blend the paint into the white along the edge, up to 526 distinct
  colours in one file, while no cup mask holds more than two colours. The fetcher assigns a
  blended pixel to whichever of the two it is nearer, which moves the outline by at most a pixel.

- **HRF-Seg+'s outlines agree with an automated disc to within a tenth of a disc radius.** *Our
  finding, 2026-11-19:* against the [SegFormer disc-and-cup](../models/segformer-disc-cup.md)
  estimates in `results/disc_estimation/hrf.csv`, the traced disc centres sit a median 22 px away
  (78 px at most) on discs of about 190 px radius, and the HRF-Seg+ disc is a median 6% smaller
  (from 11% smaller to 8% larger). Every cup lies inside its disc. This was a check that the crops
  were placed correctly, not a measure of who is right.

## 8. Notes

- One set of 45 photographs annotated by three groups is the clearest example in this catalogue of
  why the inheritance question matters: HRF, HRF-AV and HRF-Seg+ are three citations, three
  downloads and three licence positions over the same pixels.

---

**Links, licence and access last checked:** 2026-09-11; HRF-Seg+ (section 2.3) 2026-11-19
