
# MediSure Vision: A Leakage-Free, Multi-Evidence Pipeline for Pharmaceutical Blister Pack Inspection

**A computer vision research framework for pharmaceutical blister-pack inspection, combining medicine classification, defect localization, OCR, and evidence-based packaging assessment.**

MediSure Vision investigates how multiple visual and textual evidence sources can be integrated into a modular pharmaceutical inspection pipeline while maintaining a leakage-aware evaluation protocol.

The framework combines DINOv3-based medicine classification, Faster R-CNN-based defect localization, quality-routed OCR, and conservative evidence aggregation. In parallel, the research explores structure-aware progressive token routing using training-time XDoG structural priors to investigate the retention of defect-relevant visual information during token pruning.

---

## Research Overview

Pharmaceutical blister-pack inspection involves several interconnected tasks:

- Identifying the medicine product.
- Detecting and localizing packaging and pill defects.
- Extracting printed information from packaging.
- Assessing consistency between available visual and textual evidence.

These tasks are challenging because of reflective packaging surfaces, image blur, low resolution, limited task-specific data, and heterogeneous packaging conditions.

MediSure Vision addresses these challenges through a modular inspection framework and a global data-partitioning strategy designed to prevent related samples from appearing across training, validation, and test subsets.

## Key Contributions

1. **Leakage-aware dataset partitioning:** Developed a global connected-component splitting strategy using SHA256 image hashes and capture-group identifiers, eliminating 53 cross-split leakage components.
2. **Structure-aware token routing:** Investigated an XDoG-guided progressive token-selection method using L4/L8 selection, nearest-survivor recovery, and dense-to-sparse self-distillation.
3. **Comparative defect detection:** Evaluated four defect-detection architectures and selected Faster R-CNN with a MobileNetV3-Large-FPN backbone for held-out testing.
4. **Multi-evidence inspection:** Integrated medicine classification, defect localization, quality-routed OCR, and provisional reference-based evidence assessment into a single inspection workflow.

---

## System Architecture

The operational framework consists of two complementary paths:

- **Visual-analysis path:** Medicine classification and defect localization.
- **Text and identifier path:** OCR extraction and QR/barcode detection.

The outputs are combined through a conservative evidence-assessment stage. The experimental XDoG-guided token-routing component investigates efficient visual representation learning and is evaluated separately.

<p align="center">
  <img src="assets/architecture.png" alt="MediSure Vision system architecture" width="100%">
</p>

<p align="center">
  <em>Figure 1. Operational MediSure Vision processing flow.</em>
</p>

---

## Methodology

### 1. Leakage-Aware Global Dataset Splitting

Independent task-level splits can introduce data leakage when the same physical package, image, or capture sequence appears in multiple subsets.

To address this, the study constructs an undirected graph connecting task records that share:

- SHA256 image hashes.
- Capture-group identifiers.

Connected components are assigned entirely to one partition, preventing related records from being distributed across training, validation, and test sets.

**Corrected global partition:**

| Partition | Task rows |
|---|---:|
| Training | 1,429 |
| Validation | 281 |
| Test | 335 |
| **Total** | **2,045** |

The 2,045 records represent task rows rather than independent images. The manifest contains 1,741 unique SHA256 images.

The corrected split eliminated all 53 cross-split connected components and 138 cross-split SHA256/capture-group overlaps.

<p align="center">
  <img src="assets/class_distribution.png" alt="Defect and medicine class distributions" width="90%">
</p>

<p align="center">
  <em>Figure 2. Deduplicated class distributions for defect detection and medicine classification.</em>
</p>

### 2. DINOv3-Based Medicine Classification

Medicine classification uses a frozen DINOv3 ViT-S/16 backbone with a LinearMLPHead.

The classifier operates on seven medicine categories:

- Alaxan
- Bioflu
- Biogesic
- Ibuprofen
- Imodium
- Neozep
- Ponstan

The classification pipeline extracts a 768-dimensional representation using the CLS token and mean patch features.

An uncertainty threshold of 0.70 is used to flag predictions with lower confidence.

### 3. Defect Detection and Localization

Faster R-CNN with a MobileNetV3-Large-FPN backbone was selected following a comparative evaluation of four detector architectures.

The detector identifies and localizes four defect categories:

- BROKEN PILL
- CRACK PILL
- FOREIGN OBJECT
- MISSING PILL

The detection pipeline uses 640 × 640 input resolution and a confidence threshold of 0.55.

### 4. Quality-Routed OCR

The OCR component uses RapidOCR 1.4.4 with adaptive image-quality handling.

The quality-routing strategy includes:

- Upscaling low-resolution inputs.
- Applying clamped CLAHE to high-glare images.
- Using a 90-degree rotation fallback when no text detections are obtained.
- Separating extracted brand names from active ingredients.

OCR performance is reported as extraction coverage rather than accuracy because manually verified OCR ground truth was unavailable.

### 5. Structure-Aware Progressive Token Routing

A separate research component investigates whether structural guidance can help retain defect-relevant information during progressive token pruning.

The method uses:

- Frozen DINOv3 ViT-S/16 features.
- Training-time structural representations generated through bilateral smoothing and Extended Difference of Gaussians (XDoG).
- Shallow token selection at layer L4.
- Deep token selection at layer L8.
- Spatial coverage constraints and adaptive token budgets.
- Nearest-survivor recovery for reconstructing patch-level anomaly maps.
- Dense-to-sparse self-distillation.

The XDoG structural branch and dense teacher are removed during inference. The routing method therefore uses RGB input at inference.

The research evaluates image-level anomaly discrimination, patch-level localization, token retention, and computational efficiency separately.

<p align="center">
  <img src="assets/xdog_comparison.png" alt="RGB, Canny and XDoG structural comparison" width="90%">
</p>

<p align="center">
  <em>Figure 3. RGB image, naive Canny baseline, and XDoG structural line drawing.</em>
</p>

### 6. Conservative Evidence Aggregation

The integrated inspection pipeline combines:

- Medicine classification confidence.
- Defect detection outputs.
- OCR consistency.
- Provisional DINOv3 reference-gallery similarity.
- QR/barcode detection.

The evidence engine avoids definitive authentication claims. It produces conservative assessment statuses:

- **REVIEW REQUIRED**
- **INSUFFICIENT EVIDENCE**
- **NO OBVIOUS VISUAL ISSUE**

The system does not issue GENUINE or COUNTERFEIT verdicts.

---

## Experimental Results

All experiments were conducted on an NVIDIA RTX 4060 Laptop GPU with 8 GB VRAM.

### 1. Held-Out Medicine Classification

| Metric | Result |
|---|---:|
| Top-1 accuracy | **98.46%** |
| Evaluated test samples | 130 |
| Evaluated classes | 6 |
| Expected Calibration Error | 0.0111 |

The seventh class, Ponstan, had no validation or test support under the corrected global grouping and was therefore not evaluable in the held-out classification results.

### 2. Defect Detection

Faster R-CNN with MobileNetV3-Large-FPN was selected after validation comparisons.

| Metric | Validation | Held-out test |
|---|---:|---:|
| mAP@0.50 | 97.32% | **96.19%** |
| mAP@0.75 | — | 93.62% |
| mAP@0.50:0.95 | — | 75.52% |

Held-out test evaluation used 153 images and 117 ground-truth boxes. The detector produced 109 true positives, 8 false positives, and 8 false negatives.

The MISSING PILL category remained the weakest class, with reflections and empty-cavity ambiguity identified as challenges.

<p align="center">
  <img src="assets/defect_localization.png" alt="Representative blister defect localization and anomaly heatmaps" width="100%">
</p>

<p align="center">
  <em>Figure 4. Representative dense anomaly-localization maps for blister defects.</em>
</p>

### 3. Structure-Aware Token Routing

The final L4/L8 progressive routing strategy was evaluated on the validation set.

Key observations:

- Image-level anomaly AUROC remained at 100% for the reported selected sparse-routing configuration.
- Token retention reached 34.74% in the reported prune-50 configuration.
- Critical Miss Rate was reduced substantially compared with the initial pruning configuration.
- Patch-level localization performance decreased relative to dense inference.
- At 256 × 256 resolution, vectorized routing did not improve inference latency.

The dense-versus-sparse comparison reported 8.35 ms for dense inference versus 11.05–12.35 ms for the vectorized router.

A separate compute-only evaluation at 1,024 tokens achieved a 2.88× speed-up for transformer blocks 4–11. This result does not establish an end-to-end deployment speed-up.

<p align="center">
  <img src="assets/token_analysis.png" alt="Layer-wise token AUROC analysis" width="90%">
</p>

<p align="center">
  <em>Figure 5. Layer-wise token AUROC on the validation set.</em>
</p>

### 4. OCR Extraction Coverage

| Metric | Held-out test |
|---|---:|
| Any-text coverage | **56.04%** |
| Medicine-name coverage | 46.15% |
| Brand-name coverage | 43.96% |
| Active-ingredient coverage | 27.47% |

OCR coverage is not equivalent to OCR accuracy. Character error rate, word error rate, and exact-match accuracy were not evaluable because manual OCR ground truth was unavailable.

---

## Dataset and Evaluation Summary

| Task | Training | Validation | Test | Total |
|---|---:|---:|---:|---:|
| Anomaly/defect detection | 637 | 136 | 153 | 926 |
| Medicine classification | 616 | 109 | 130 | 855 |
| Provisional authentication | 176 | 36 | 52 | 264 |
| **Total** | **1,429** | **281** | **335** | **2,045** |

The global split is shared across task families to prevent related image records from crossing evaluation boundaries.

## Limitations

The study identifies several limitations:

1. **Authentication verification:** No independently verified genuine-packaging references or authoritative serialization services were available. Consequently, definitive genuine/counterfeit classification was not possible.
2. **OCR evaluation:** Manual OCR ground truth was unavailable, so extraction coverage could be reported, but OCR accuracy could not be established.
3. **Challenging defect cases:** MISSING PILL detection remained more difficult because of specular foil reflections and empty-cavity ambiguity.
4. **Token-routing efficiency:** The proposed routing method reduced token count but introduced selector overhead and did not improve end-to-end latency at 256 × 256 resolution.
5. **Localization trade-off:** Sparse routing preserved image-level anomaly discrimination but reduced patch-level localization fidelity.
6. **Class coverage:** Strict global grouping left Ponstan without validation or test samples, preventing its held-out evaluation.

## Future Work

The paper identifies the following research directions:

- Acquiring independently verified genuine-packaging references and access to authoritative serialization services.
- Establishing a manually verified OCR evaluation dataset.
- Improving representation of challenging MISSING PILL cases.
- Investigating fused sparse-attention kernels at higher input resolutions.
- Establishing efficiency improvements through end-to-end latency measurements.

## Technology and Research Stack

| Category | Technologies |
|---|---|
| Vision backbone | DINOv3 ViT-S/16 |
| Object detection | Faster R-CNN |
| Detection backbone | MobileNetV3-Large-FPN |
| OCR | RapidOCR 1.4.4 |
| Structural processing | Bilateral smoothing, XDoG |
| Deep learning | PyTorch |
| Model tooling | timm |
| Image processing | OpenCV |
| Hardware | NVIDIA RTX 4060 Laptop GPU (8 GB) |

## Repository Scope

This repository serves as a research showcase documenting the methodology, experimental evaluation, findings, and limitations presented in the MediSure Vision paper.

The documentation and figures are intended to reflect the reported research accurately. Results should be interpreted within the evaluation protocols and sample sizes specified in the paper.
