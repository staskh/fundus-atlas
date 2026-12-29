# Segmentation, classification and foundation models

Single trained networks that turn a colour-fundus photograph into masks, landmark locations, a grade,
or a general-purpose summary that others adapt to a task. Each row links to a detail page describing that model: what it produces, what it was trained
on, where its weights are, what its authors report about it, and which catalogued pipelines run it.

Models that go on to compute vessel width, tortuosity or other measurements are pipelines, and are
catalogued in [PROJECTS.md](PROJECTS.md) instead.

This is a lookup table, not a ranking. A model that scores well on the images it was trained on may
do poorly on yours, which is why the training data is a column here.

## 1. Summary

Grouped by purpose. Within each group the most recently committed model comes first.

### 1.1 Quality — is this photograph good enough to measure?

| Model | Produces | Architecture | Grid (in → out) | Trained on | Weights | Training code | License | Used by | Last commit | Last checked |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Fundus Image Toolbox quality](models/fit-quality.md) | Gradeable / ungradeable, as a probability | ResNets and EfficientNets, ensemble of 10 | 512² (no mask) | DeepDRiD, DrimDB | Yes | Yes, in the repository | MIT; weights' own Zenodo record | — | 2026-08 | 2026-09-12 |
| [VascX quality](models/vascx-quality.md) | Three unnamed class scores | U-Net ensemble | 1024² square, then **224²** into the network | EyeQ | Yes | No | Code not stated; weights AGPL-3.0 | [VascX](projects/vascx.md) | 2026-08 | 2026-09-14 |
| [AutoMorph quality grader](models/automorph-quality-grader.md) | Good / Usable / Reject | EfficientNet, ensemble of 8 | 512² (no mask) | EyeQ training split, 12,543 EyePACS images | Yes | No | Apache-2.0 (host repository) | [AutoMorph](projects/automorph.md) | 2025-06 | 2026-09-15 |
| [QuickQual](models/quickqual.md) | Good / Usable / Bad probabilities | Frozen DenseNet121 features plus an SVM | short side 512, aspect kept (no mask) | EyeQ (SVM fitted); ImageNet (frozen features) | Yes | Not applicable — nothing is trained | None stated | — | 2023-11 | 2026-09-14 |
| [QuickQual-MEME](models/quickqual-meme.md) | One probability that the photograph is bad — **no classes** | Frozen DenseNet121, nine features, a nine-weight linear model | short side 512, aspect kept (no mask) | EyeQ (parameters fitted); ImageNet (frozen features) | Yes — ten numbers printed in the README | No, and the feature selection is not published | None stated | [AutoMorphalyzer](projects/automorphalyzer.md) | 2023-11 | 2026-09-15 |

### 1.2 Vessels — blood vessels as a single class

| Model | Produces | Architecture | Grid (in → out) | Trained on | Weights | Training code | License | Used by | Last commit | Last checked |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [VascX vessels](models/vascx-vessels.md) | Blood vessels, one class | U-Net ensemble | 1024² | CHASE-DB1, DR HAGIS, HRF, RETA, FIVES, Leuven-Haifa, Rotterdam Study | Yes | No | Code not stated; weights AGPL-3.0 | [VascX](projects/vascx.md) | 2026-08 | 2026-09-10 |
| [LightVesselNet](models/lightvesselnet.md) | Blood vessels, one class | Encoder–bottleneck–decoder, depthwise-separable with SE and multi-scale attention, **75k parameters** | **Native, no resize in the code** — the paper says 512² | DRIVE, STARE, CHASE-DB1, FIVES, HRF | **No** | Yes — one notebook, `EPOCHS = 1` as committed | **None stated** | — | 2026-06 | 2026-09-19 |
| [LCNet](models/lcnet.md) | Blood vessels, one class | U-shaped, depthwise-separable, coordinate attention and ASPP, 2.65M parameters | **Unknown** — no code located | DRIVE, STARE, CHASE-DB1, IOSTAR | **No** | **No — none located** | Not applicable | — | Not applicable | 2026-09-19 |
| [LHU-VT](models/lhu-vt.md) | Blood vessels, one class | U-Net with **octonion** (hypercomplex) convolutions, trained with a vessel-thickness-weighted Dice loss | **Unknown** — no code located | CHASE-DB1, DRIVE, STARE, HRF | **No** | **No — none located** | Not applicable | — | Not applicable | 2026-09-19 |
| [FR-UNet vessel ensemble](models/frunet-fives.md) | Blood vessels, as a fraction of five members voting | FR-UNet, ensemble of 5 | 512² → back to original | FIVES | Yes | Yes, upstream | **None stated**, weights included | — | 2026-05 | 2026-09-12 |
| [SEGAN vessel segmenter](models/segan-vessel.md) | Blood vessels, one class | GAN-based U-Net, 8.6M parameters, ensemble of 10 sigmoids | 912² → back to original, thresholded there | DRIVE, STARE, CHASE-DB1, HRF, IOSTAR, LES-AV (`ALL-SIX`) | Yes | No | Apache-2.0 (host repository) | [AutoMorph](projects/automorph.md), [AutoMorphalyzer](projects/automorphalyzer.md), [AutoMorphClass](projects/automorphclass.md) | 2025-06 | 2026-09-10 |
| [LWNet](models/lwnet.md) | Blood vessels, one class | W-Net, two chained U-Nets, ~70k parameters | 512² → back to original | DRIVE, CHASE-DB, HRF | Yes | Yes, in the repository | MIT | — | 2024-01 | 2026-09-10 |

### 1.3 Artery/vein — arteries separated from veins

| Model | Produces | Architecture | Grid (in → out) | Trained on | Weights | Training code | License | Used by | Last commit | Last checked |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [OCULARNet](models/ocularnet.md) | Artery, vein, **crossings**, background | U-Net with RepVGG-b3 encoder | 1024², **only with `--resize`** | 14 public A/V datasets | Yes | Yes, in the repository | Weights MIT (model card); code none stated | [OCULARNet](projects/ocularnet.md) | 2026-08 | 2026-10-11 |
| [OCULARNet-nano](models/ocularnet-nano.md) | Artery, vein, **crossings**, background | U-Net with RepVGG-a0 encoder, ensemble of 5 | 1024², **only with `--resize`** | The same 14 datasets, five folds | **Withdrawn** — the URLs answer 401 | Yes, in the repository | None stated | [OCULARNet](projects/ocularnet.md) | 2026-08 | 2026-10-11 |
| [VascX artery/vein](models/vascx-artery-vein.md) | Artery against vein, **softmax — no crossings** | U-Net ensemble | 1024² | RITE, HRF-AV, LES-AV, Leuven-Haifa, Rotterdam Study | Yes | No | Code not stated; weights AGPL-3.0 | [VascX](projects/vascx.md) | 2026-08 | 2026-09-10 |
| [Retina-MVP A/V](models/retina-mvp-av.md) | Background, artery, vein | U-Net with a ResNet-34 encoder | 512² → back to original, nearest neighbour | **Unknown — none named** | Yes | Yes, in the repository | **None stated** | — | 2025-12 | 2026-09-16 |
| [AutoMorph artery/vein](models/automorph-artery-vein.md) | Background, artery, vein, crossings | GAN-based binary-to-multi fusion, ensemble of 8 | 720² → back to original, nearest neighbour | DRIVE-AV, HRF-AV, LES-AV combined (`ALL-AV`) | Yes | No — the architecture's training code is in Learning-AVSegmentation | Apache-2.0 host, **over GPL-3.0 code** | [AutoMorph](projects/automorph.md), [AutoMorphalyzer](projects/automorphalyzer.md), [AutoMorphClass](projects/automorphclass.md) | 2025-06 | 2026-09-18 |
| [LUNet](models/lunet.md) | Arterioles and venules | U-Net variant, TensorFlow | 1472² | UZLF (Leuven-Haifa) 1444×1444 | Yes | Yes, in the repository | **CC BY-NC 4.0 — non-commercial** | — | 2024-12 | 2026-09-10 |
| [Big W-Net](models/big-wnet.md) | Artery against vein | W-Net, larger configuration | 512² or 1024², by config | DRIVE-AV, HRF-AV | Yes | Yes, in the repository | MIT | — | 2024-01 | 2026-09-10 |
| [CF-Loss U-Net](models/cf-loss.md) | Background, artery, vein, **uncertain** (crossings and unidentified vessels) | U-Net, trained against vessel density and fractal dimension | 720² → back to original, bicubic | DRIVE-AV, LES-AV, HRF-AV — **one set of weights each** | Yes | Yes, in the repository | MIT; weights none stated | — | 2023-05 | 2026-10-13 |
| [BF-Net](models/bf-net.md) | Artery against vein, by binary-to-multi fusion | GAN-based, main plus branch generator | 720² → back to original | DRIVE-AV, LES-AV, HRF-AV | Yes | Yes, in the repository | GPL-3.0 | [AutoMorph](projects/automorph.md), [AutoMorphalyzer](projects/automorphalyzer.md), [AutoMorphClass](projects/automorphclass.md) | 2023-02 | 2026-09-18 |
| [VC-Net](models/vc-net.md) | Background, crossing, vein, artery, **plus a vessel map** | U-Net decoder on a Res2Net-50 encoder, vessel branch constraining the A/V branch | **Native, padded to a multiple of 512** (32 for DRIVE); 512² patches | DRIVE-AV, HRF-AV, LES-AV, Tongren, Kailuan — **one set of weights each** | **No — none published** | Yes, in the repository | **None stated** | — | 2021-04 | 2026-09-19 |

### 1.4 Disc/cup — the optic disc, the optic cup, or both

| Model | Produces | Architecture | Grid (in → out) | Trained on | Weights | Training code | License | Used by | Last commit | Last checked |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [VascX disc](models/vascx-disc.md) | Optic disc (no cup) | U-Net ensemble | 1024² | ORIGA, PAPILA, IDRiD, ADAM, PALM, REFUGE2, Rotterdam Study | Yes | No | Code not stated; weights AGPL-3.0 | [VascX](projects/vascx.md) | 2026-08 | 2026-09-10 |
| [AutoMorph disc-and-cup](models/automorph-disc-cup.md) | Optic disc **and cup** | W-Net retrained for this task, ensemble of 8 | 512² → back to original | REFUGE (800), GAMMA (100) | Yes | No — architecture's training code is in lwnet | Apache-2.0 (host); MIT architecture | [AutoMorph](projects/automorph.md), [AutoMorphalyzer](projects/automorphalyzer.md), [AutoMorphClass](projects/automorphclass.md) | 2025-06 | 2026-09-10 |
| [SegFormer disc/cup (pamixsun)](models/segformer-disc-cup.md) | Optic disc and cup | SegFormer transformer, single model | 512² in, 128² logits out | REFUGE | Yes, on Hugging Face | No | Apache-2.0 | — | 2023-09 | 2026-09-10 |
| [ISFA](models/isfa.md) | Optic disc and cup | DeepLabv3+ with edge attention, image synthesis and feature alignment | 256² | REFUGE (source); Drishti-GS, RIM-ONE-r3 (unlabelled targets) | **No** | Partly — the image-synthesis stage was never released | None stated | — | 2021-08 | 2026-09-16 |
| [BEAL](models/beal.md) | Optic disc and cup | DeepLabv3+ with MobileNetV2 backbone, boundary and entropy discriminators | 512² trained; as-stored at test | REFUGE (source); Drishti-GS, RIM-ONE-r3 (unlabelled targets) | Yes | Yes, in the repository | MIT | — | 2021-05 | 2026-09-10 |
| [LUNet v2 disc (`lunetv2_odc`)](models/lunetv2-odc.md) | Optic disc and optic cup; PVBM reads only the disc | Unknown | 512² → back to original | **Unknown** | Yes, from an unversioned Google Drive file | No | None stated; ancestor is CC BY-NC 4.0 | [PVBM](projects/pvbm.md), [OCULARNet](projects/ocularnet.md) | Not applicable | 2026-09-16 |

### 1.5 Other — landmarks and everything else

| Model | Produces | Architecture | Grid (in → out) | Trained on | Weights | Training code | License | Used by | Last commit | Last checked |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Fundus Image Toolbox fovea and disc locator](models/fit-fovea-od.md) | Fovea and disc centres, as points | EfficientNet-B3, multi-task | 350² centre crop (points, no mask) | ADAM, REFUGE, IDRiD | Yes | Yes, in the repository | MIT; weights' own Zenodo record | — | 2026-08 | 2026-09-12 |
| [VascX fovea](models/vascx-fovea.md) | Fovea location, as a point | U-Net ensemble | 1024² (point, no mask) | IDRiD, ADAM, PALM, REFUGE2, Rotterdam Study | Yes | No | Code not stated; weights AGPL-3.0 | [VascX](projects/vascx.md) | 2026-08 | 2026-09-10 |
| [RLAD](models/rlad.md) | **Synthetic photographs**, conditioned on a vessel, disc/cup and lesion layout — for training data, not measurement | Diffusion transformer (DiT-XL/2), plus three SwinV2 layout segmenters | 512² generated; layout read at up to 2048² | UZLF, GRAPE, MESSIDOR, PAPILA, MAGREB, ENRICH, EyePACS, G1020, IDRiD, ODIR and three more | **No** | Yes, in the repository | **Contradictory**: LICENSE is Apache-2.0, README says CC BY-NC 4.0 | — | 2025-07 | 2026-09-17 |
| [SuperRetina](models/superretina.md) | Keypoints matching one photograph to another of the same eye | Keypoint detector and descriptor, SuperPoint family | 512² (points and a transform) | See the paper | Yes | Yes, upstream | **None stated**, weights included | — | 2023-02 | 2026-09-12 |

### 1.6 Foundation — general-purpose encoders, to be adapted

A foundation model has looked at a very large number of photographs and learned to summarise one as a
list of numbers. **It answers no clinical question as downloaded**: somebody still has to train a final
step on labelled cases. Those marked *photograph-to-phrase match* can also say which of several written
descriptions fits a photograph best, without that step.

| Model | Produces | Architecture | Grid (in → out) | Trained on | Weights | Training code | License | Used by | Last commit | Last checked |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [RET-CLIP](models/ret-clip.md) | Feature vector; **photograph-to-phrase match**, **Chinese text** | ViT-B/16 with Chinese RoBERTa | 224², a left and right pair (no mask) | Beijing Tongren Hospital, 193,865 patients | Yes | Yes, in the repository | **CC BY-NC 4.0 — non-commercial** | — | 2026-12 | 2026-12-29 |
| [RETFound Plus](models/retfound-plus.md) | Feature vector, learned from repeat visits | ViT-L/16 | 224² centre crop (no mask) | Shanghai cohorts, 1.3M photographs | Yes | Fine-tuning only | **CC BY-NC 4.0 — non-commercial** | — | 2026-12 | 2026-12-29 |
| [RETFound](models/retfound.md) | Feature vector | ViT-L, five fundus checkpoints | 224² centre crop (no mask) | Moorfields (diabetic patients) and Kaggle EyePACS, 904,170; siblings on Moorfields or Shanghai | Yes, behind an access form | Fine-tuning only | **CC BY-NC 4.0 — non-commercial** | — | 2026-11 | 2026-12-29 |
| [RFM](models/rfm.md) | Feature vector | ViT-B/16 from DINOv3, 64M parameters | 336² (no mask) | North East London screening, 4.3M photographs | Yes | Final step only | Code MIT; weights DINOv3 License | — | 2026-10 | 2026-12-29 |
| [ViLReF](models/vilref.md) | Feature vector; **photograph-to-phrase match**, **Chinese text** | ViT-B/16 or ResNet-50, with Chinese RoBERTa | 224² (no mask) | Beijing Tongren Hospital, 451,956 photographs | Yes | Yes, per the README | **None stated**, weights included | — | 2026-08 | 2026-12-29 |
| [M-FunFound](models/m-funfound.md) | Feature vector | ResNet-50, trained on normal against abnormal | 512² (no mask) | Seoul health-check centre, 113,645 photographs | Yes | No | **Contradictory**: README says CC BY-NC 4.0, LICENSE says CC BY-NC-SA 4.0 | — | 2026-05 | 2026-12-29 |
| [EyeCLIP](models/eyeclip.md) | Feature vector; **photograph-to-phrase match** | CLIP ViT-B/32 | 224² centre crop (no mask) | 227 Chinese hospitals, 2.8M images of 11 kinds | Yes | Yes, in the repository | **None stated**, weights included | — | 2026-03 | 2026-12-29 |
| [UrFound](models/urfound.md) | Feature vector | ViT-B/16 | 224² (no mask) | 25 public photograph collections, 103,786, and OCT | Yes | Yes, in the repository | MIT | — | 2025-12 | 2026-12-29 |
| [FLAIR](models/flair.md) | Feature vector; **photograph-to-phrase match** | ResNet-50 with BioClinicalBERT | 512², padded (no mask) | 31 public collections by the training script | Yes | Yes, in the repository | Apache-2.0, weights included | — | 2025-11 | 2026-12-29 |
| [PRETI](models/preti.md) | Feature vector, learned with **age and sex** | ViT-B | 224² (no mask) | Six institutions **including UK Biobank**, 1.0M photographs | Yes | Yes, in the repository | **None stated**, weights included | — | 2025-08 | 2026-12-29 |
| [RetiZero](models/retizero.md) | Feature vector; **photograph-to-phrase match** | RETFound frozen, with adapters; BioClinicalBERT | 224² (no mask) | Public collections, journals and web, 341,896 pairs | Yes | Yes, in the repository | **None stated**; contains RETFound, CC BY-NC 4.0 | — | 2025-07 | 2026-12-29 |
| [DINORET](models/dinoret.md) | Feature vector | DINOv2 ViT-B/14, three variants | 224² (no mask) | Kaggle EyePACS, DDR, AIROGS | On request, approved by hand | Fine-tuning only | **CC BY-NC 4.0 — non-commercial** | — | 2025-06 | 2026-12-29 |
| [RETFound-Green](models/retfound-green.md) | Feature vector | ViT-S/14 from DINOv2 | 392² (no mask) | AIROGS, DDR, ODIR-2019 — 75,000 photographs | Yes | Yes, in the repository | **Custom, non-commercial; bars any project with industry involvement** | — | 2025-06 | 2026-12-29 |
| [VisionFM](models/visionfm.md) | Feature vector | ViT-B/16, one encoder per image type | 224² (no mask) | 3.4M images of eight kinds; fundus share not established | Yes | Yes, in the repository | **CC BY-NC 4.0 — non-commercial** | — | 2025-06 | 2026-12-29 |
| [RETFound-DE](models/retfound-de.md) | Feature vector | ViT-L/16 | 224² centre crop (no mask) | About 1M generated photographs, then 150,786 real | Yes | Yes, in the repository | **CC BY-NC 4.0 — non-commercial** | — | 2024-08 | 2026-12-29 |
| [KeepFIT](models/keepfit.md) | Feature vector; **photograph-to-phrase match** | ResNet-50 with BioClinicalBERT | 512², padded (no mask) | 30 public collections, and captions from four atlases | Yes | Yes, in the repository | **None stated**, weights included | — | 2024-05 | 2026-12-29 |

**Where the authors tested cardiovascular outcomes.** Most did not. These are the authors' own figures on
different people with different definitions, so **the rows cannot be ranked against each other**.
*Internal* means tested on the population the model was adapted on; *external* means on another.

| Model | Outcome | Internal | External |
| --- | --- | --- | --- |
| [EyeCLIP](models/eyeclip.md) | Stroke; heart attack | AUROC 0.641; 0.596 (UK Biobank) | Not reported |
| [PRETI](models/preti.md) | Coronary artery calcium, present-day | AUROC 0.899 | Not reported |
| [RETFound](models/retfound.md) | 3-year heart failure; heart attack; ischaemic stroke | AUROC 0.794; 0.737; 0.754 | AUROC 0.674; 0.594; 0.586 (UK Biobank) |
| [RETFound Plus](models/retfound-plus.md) | 5-year stroke; heart attack; hypertension | C-index 0.812; 0.944; 0.753 | Weaker than internal; levels not recorded here |
| [RFM](models/rfm.md) | 3-year heart attack; ischaemic stroke | AUROC 0.665; 0.677 | AUROC 0.664; 0.685 (UK Biobank) |

No comparison with an established clinical risk score was found for any of them, and
**none of these authors was found to publish a cardiovascular version**. Two other groups have published one
built on RETFound, for atrial fibrillation and for hypertension: see [CVD.md](CVD.md) §4. The other eleven
pages record no cardiovascular test in the material read.

## 2. How to read this table

- **Purpose groups** — every model belongs to exactly one of six: quality, vessels, artery/vein,
  disc/cup, other, foundation. A repository that publishes several models appears once per model, in the group
  each belongs to, because a reader comparing artery/vein models needs one row per model rather than
  one row per release.
- **Grid (in → out)** — the pixel raster the model works on: the size the image is resampled to
  before inference, and the size of the mask that comes back. It is the most consequential column
  for comparing models, because every biomarker measured in pixels is measured on this grid: a
  4-pixel vessel width means one thing at 512 and another at 1472, and two models' masks cannot be
  compared pixel-for-pixel unless their grids match. `→ back to original` means the code resamples
  the mask to the input photograph's own dimensions before returning it. Each model page records
  where the grid is set in code, because papers and model cards usually omit it.
- **Trained on** — the datasets used to fit the model. A model cannot be fairly evaluated on a
  dataset it was trained on, so this column decides which benchmarks mean anything for a given
  model. `Unclear` means the papers or code did not state a split. For a foundation model this is what
  it was *pre-trained* on: it saw those photographs, usually without their labels, so they are not
  held out either.
- **Architecture** — `ensemble of N` matters: running one member of an ensemble is not the same model
  as the published one, and some pipelines do exactly that to save time.
- **Weights** — whether trained weights can be obtained from the authors. `Unknown` means we could
  not establish it, not that they are unavailable.
- **Training code** — whether the model can be retrained on your own images, and where that code
  lives. Weights and training code are often published in different repositories.
- **Used by** — which pipelines in [PROJECTS.md](PROJECTS.md) run this model. A model used by
  several pipelines is a shared dependency: those pipelines agreeing with each other is weaker
  evidence than it appears.
- **Last commit** — the year and month of the model repository's most recent commit, as a rough
  signal of maintenance. An old date is not a fault; a published model may need no changes.
- **Known defects** are not in this table. Every detail page carries a section 10 recording bugs
  that change the masks or the numbers derived from them. `None recorded` there means no finding,
  not a clean bill of health.

## 3. Arteriovenous crossings — which artery/vein models can express one

Where an artery passes over a vein, the projection is **both vessels at once**. Whether a model can
say so is not a quality difference, it is a difference in what the output can represent — and it
decides whether a long vessel survives as one vessel or is cut into pieces.

*Established by reading each model's published inference code, 2026-10-02, and by measuring the
overlap in the masks each produced on five [HRF](datasets/hrf.md) photographs.* HRF's reference
standard marks crossings as their own colour, and this atlas's store writes a crossing into **both**
masks, so there is something to miss: 3.39% of the expert's vessel pixels are crossings.

**Read the expert's 3.39% as a floor, not as the truth.** HRF-AV marks only about 77% of its
crossings as crossings, and on ten of its forty-five photographs most are left as a gap in one
vessel instead — [hrf.md](datasets/hrf.md) §7. So the right figure for a model to reproduce is
higher than 3.39%, by an amount nobody here has established, and the column below is useful for
telling *capability* apart rather than for ranking the numbers against the reference.

| Model | Output head | Fourth class | What becomes of it | artery ∩ vein measured |
| --- | --- | --- | --- | --- |
| [BF-Net](models/bf-net.md) | softmax, 4 exclusive classes | **crossing** | added to artery *and* to vein | 4.04% |
| [AutoMorph A/V](models/automorph-artery-vein.md) | softmax, 4 exclusive classes | **crossing** | added to both | 2.85% |
| [LUNet](models/lunet.md) | **independent sigmoids** | none, and none needed | — | 2.39% |
| [OCULARNet](models/ocularnet.md) | softmax, 4 exclusive classes | **crossing** | added to both | 1.64% |
| [OCULARNet-nano](models/ocularnet-nano.md) | softmax, 4 exclusive classes | **crossing** | added to both | not benchmarked |
| [VC-Net](models/vc-net.md) | softmax, 4 classes, plus a vessel head | **crossing** | not benchmarked | not benchmarked |
| [CF-Loss U-Net](models/cf-loss.md) | softmax, 4 exclusive classes | *uncertain* — **crossings and unidentified vessels together** | scored as its own class by its authors; not benchmarked | not benchmarked |
| [Big W-Net](models/big-wnet.md) | softmax, 4 classes → **argmax over 3** | *uncertain* | **split half to artery, half to vein, then argmaxed** — so never both | not benchmarked |
| [Retina-MVP A/V](models/retina-mvp-av.md) | softmax, 3 classes → argmax | none | — | not benchmarked |
| [VascX A/V](models/vascx-artery-vein.md) | softmax, 4 exclusive classes | *unclassified*, **not a crossing class** | read past | **0.000%** |

**There are only two ways to express a crossing, and a model has to do one of them.**

- **A crossing class that is folded back into both vessels.** Six of the ten carry one, though CF-Loss U-Net's also holds vessels its annotators could not classify. It is worth
  being clear about why the folding is necessary: inside a softmax a crossing class is a *third
  label*, not an overlap — the network says "crossing here", not "artery and vein here". The overlap
  appears only because an adapter puts those pixels back into both masks, which is what an annotator
  meant by marking them.
- **Independent per-class outputs.** LUNet alone takes this route: three sigmoid channels rather than
  one softmax, so the network can assert artery and vein at the same pixel with no crossing class at
  all. It produces 2.39% overlap having never been told crossings exist.

**Three models cannot express one, by three different routes.** Retina-MVP never had a fourth class.
Big W-Net has one, calls it *uncertain*, and its published inference redistributes its probability
evenly into artery and vein before argmaxing over three — a deliberate choice that guarantees
exclusivity. VascX has a fourth class that is neither crossing nor redistributed: this atlas
measured it covering about 1.3% to 1.8% of predicted vessel and capturing only 6% to 13% of the
expert's crossing pixels, so folding it into both would not recover them.

**Why it matters beyond a mask.** A model that cannot mark a crossing cuts the losing vessel there,
and no tracer in this atlas puts it back: see [vessel tracing](biomarkers/vessel-tracing.md) §3.2.1,
where a **single pixel** of gap permanently splits a VascX vessel in two. So the column above is not
cosmetic — it decides whether a per-vessel biomarker is measured on vessels or on fragments.

**What this table does not say.** That a model producing overlap is more accurate. A segmenter that
marks a crossing has recorded the ambiguity rather than resolved it, and this atlas has no
measurement of whose crossings are in the right *places*. Note also that BF-Net produces more
overlap than the expert drew and OCULARNet about half as much, which is a difference nobody should
read as skill without a measurement aimed at it.

## 4. Considered and not included

**What decides inclusion here:** a public fundus model whose provenance a reader can establish —
published weights or training code, plus enough documentation to say what the model is: its
architecture, its training data, its licence, and how to run it. Any one of a publication, a stated
evaluation, use by a catalogued pipeline, or evident adoption with a working interface is enough to
justify a page. Being used by a pipeline is not required; several entries above have none, because
the comparison tables need baselines and readers arrive looking for models by name.

Two entries show the edges. [ISFA](models/isfa.md) publishes no weights, but its method is published
and cited, and its page records what is missing. [SegFormer disc/cup](models/segformer-disc-cup.md)
publishes no metrics and no paper, but states its architecture, training set and licence and runs
from four lines of code — an unmeasured model with clear provenance is precisely what an independent
comparison is for. What stays out is the undocumented upload: weights with no stated training data,
no licence, or a model card left as "[More Information Needed]". A model nobody can establish
anything about teaches a reader nothing, however genuine it may be.

Everything below was looked at and left out, with the reason, so nobody repeats the search.

### 4.1 Not trained models

- **Classical, untrained methods** — retipy's OpenCV vessel segmentation and ARIA's wavelet-based
  vessel detection are algorithms, not trained models, so there is nothing to record about training
  data or weights. They are described on their project pages,
  [retipy](projects/retipy.md) and [ARIA](projects/aria.md).
- **[MCF-Net](https://github.com/HzFu/EyeQ)** (the model published with the EyeQ dataset) — its
  authors state the original weights are no longer usable after library version changes and
  recommend retraining, and no catalogued pipeline uses it. It is named on the
  [AutoMorph quality grader](models/automorph-quality-grader.md) page, which learns from EyeQ's
  labels rather than from this model.

### 4.2 Kaggle's model hub

Searched for fundus, retinal, vessel, optic disc, artery/vein and segmentation terms. It holds two
retinal vessel U-Nets, neither with a publication or a stated evaluation, so neither is assessable:

- [adityabhongade/unet-for-retinal-blood-vessel-segmentation](https://www.kaggle.com/models/adityabhongade/unet-for-retinal-blood-vessel-segmentation)
  — trained on DRIVE, expecting a preprocessed green channel, with a model card left half-templated.
- [prashantdixit07/retina_blood-vessel-segmentation](https://www.kaggle.com/models/prashantdixit07/retina_blood-vessel-segmentation)
  — no description at all.

The rest of the fundus material there is disease classification or general-purpose models, which is
a different task from vascular segmentation and out of this catalogue's scope:
[R-FAMNet](https://www.kaggle.com/models/kunalsinghh25/r-famnet-retinal-disease-classification),
[MaxGRNet](https://www.kaggle.com/models/fuyadhasanbhoyan/maxgrnet) and
[Qwen-VL fine-tunes](https://www.kaggle.com/models/durgeshrao9993/qwen-2-5-vl-7b-finetuned). There is
also [a RETFound copy](https://www.kaggle.com/models/tantai31124/retfound-mae-fundus); the original is
catalogued as [RETFound](models/retfound.md).

### 4.3 Hugging Face

Searched for fundus, retina, vessel, optic disc, artery/vein, cup and glaucoma segmentation terms.
One model was catalogued from it: [SegFormer disc/cup](models/segformer-disc-cup.md). The rest
divides into three groups.

**Out of scope by task.** Diabetic-retinopathy grading classifiers — the
[ClementP/FundusDRGrading-*](https://huggingface.co/models?search=ClementP/FundusDRGrading) family,
about twenty severity classifiers, one per backbone, MIT-licensed, each carrying per-dataset
quadratic-kappa scores on APTOS, EYEPACS, IDRID and DDR in its model card (for example
[efficientnet_b0](https://huggingface.co/ClementP/FundusDRGrading-efficientnet_b0)). Whole-image
disease grading is a different task from vascular measurement, so those models do not belong here,
but **the project's stated purpose is the same as this atlas's** — "the reported performance metrics
are not always consistent in the literature. Our goal is to provide a fair comparison between
different models using the same datasets and evaluation protocol" — which makes it a precedent worth
reading before designing our own comparison tables, and a model of how to put metrics in a card.
Also out of scope by task: chat-style models that answer questions about a photograph in prose —
[Fundus-R1](https://huggingface.co/Kimokcheon/Fundus-R1-7B) and
[RetinaVLM](https://huggingface.co/manifestasi/RetinaVLM-300M) — and
[face-detection models](https://huggingface.co/py-feat/retinaface) that merely share the "retina"
name.

**Out of scope by biomarker family**, but a candidate if the atlas ever extends to lesions:
[ClementP/fundus-lesions-segmentation-unet_seresnext50_32x4d](https://huggingface.co/ClementP/fundus-lesions-segmentation-unet_seresnext50_32x4d)
— MIT, with per-dataset metrics for microaneurysms, exudates, haemorrhages and cotton-wool spots on
IDRID, FGADR, DDR, MESSIDOR and RETLES.

**Excluded as undocumented:**

- [ClementP/fundus-odmac-segmentation-unet-maxvit_small_tf_512](https://huggingface.co/ClementP/fundus-odmac-segmentation-unet-maxvit_small_tf_512)
  — optic disc and macula, no licence and an auto-generated card.
- [MHasanUnical/multiscale-input-vessel-segmentation-model](https://huggingface.co/MHasanUnical/multiscale-input-vessel-segmentation-model)
  — MIT, but an empty card.
- [izzudd/retina-segmentation-chase](https://huggingface.co/izzudd/retina-segmentation-chase) — a
  UNet++ whose card leaves dataset and metrics as "[More Information Needed]".

One further artery/vein model has since been catalogued from Hugging Face:
[Retina-MVP A/V](models/retina-mvp-av.md), published in 2025-12 with no model card, no licence and
no statement of what it trained on. Beyond it and the already-catalogued
[VascX](models/vascx-artery-vein.md) weights — whose repository name the search terms do not
match — no usable artery/vein model was found.
Two near-misses by the same author are worth naming so nobody chases them:
[ClementP/AVSeg](https://huggingface.co/ClementP/AVSeg) announces artery/vein segmentation but
contains no weights at all, only a licence file, and
[ClementP/FundusSegmenter](https://huggingface.co/ClementP/FundusSegmenter) holds an
`ensemble_segmenter.onnx` with no model card, no licence and no statement of what it segments. That
[author's account](https://huggingface.co/ClementP) is worth watching regardless: it also holds
choroid segmentation and OCT models, several of which would be in scope if this atlas widens.

### 4.4 SegFormer elsewhere

The architecture itself ([Xie et al., 2021](https://arxiv.org/abs/2105.15203)) is general-purpose,
not a fundus model. Kaggle's SegFormer entries are the
[official Keras port](https://www.kaggle.com/models/keras/segformer) and uploads for unrelated tasks.
It reaches this atlas in three ways: the Hugging Face disc-and-cup model catalogued above; as a
training option in OCULAR's model factory, recorded on [OCULARNet](models/ocularnet.md); and in
small GitHub repositories fine-tuning it for retinal vessels:

- [Acederys/SegFormer-Fundus-AVSeg](https://github.com/Acederys/SegFormer-Fundus-AVSeg) —
  artery/vein, weights apparently committed but no documentation.
- [523vishwanath/retinal-vessel-segmentation](https://github.com/523vishwanath/retinal-vessel-segmentation)
  — claims 78.0% mIoU, no licence.
- [Yves-Byiringiro/retinal-vessel-segmentation](https://github.com/Yves-Byiringiro/retinal-vessel-segmentation)
  and [dusengemedia/Retinal_Vessel_Segmentation_segformer](https://github.com/dusengemedia/Retinal_Vessel_Segmentation_segformer)
  — a duplicated pair from one group evaluating SegFormer across eight public datasets.

None of those four is catalogued: no publication was found and none has more than zero stars.
**The eight-dataset evaluation is worth revisiting for the comparison tables** as prior work, if a
paper appears.

### 4.5 Foundation models

Looked for in published comparisons, on GitHub and on Hugging Face, 2026-12-29. Left out:

- **Weights not released** — [RET-CLIP+](https://github.com/sStonemason/RET-CLIP-PLUS), code only, and
  [ReVision](https://arxiv.org/abs/2512.14499), promised on publication. ReVision reports 5-year
  cardiovascular prediction on UK Biobank, so it is worth checking again.
- **A different kind of image** — RetFiner and RETFound's `mae_natureOCT` checkpoint read OCT scans.
- **Undocumented** — MM-Fundus-CLIP on Hugging Face, with no paper and no statement of its training data.
- **Copies** — RETFound re-uploads, such as
  [bitfount/RETFound_MAE](https://huggingface.co/bitfount/RETFound_MAE). Use the authors' own records.
- **Not fundus models** — DINOv2, DINOv3 and CLIP, trained on everyday pictures. Several rows of section
  1.6 start from them.

This list is what the search found, not proof that nothing else exists.

## 5. Adding a model

Model pages follow a fixed structure so they can be read against each other. Load the
`document-model` skill, which defines that structure and this table's columns, before adding or
changing an entry.
