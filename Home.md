# Roadmap: From Legacy Port to AI-Driven Reporting Hub

This roadmap outlines the evolution of **K-pacs.neo** from a .NET 10 port of the original Delphi K-PACS to a modern, AI-augmented radiological workstation.

---

## Phase 1: Core Engine & Volumetric Foundation
*Goal: Transition from slice-based viewing to a high-performance 3D voxel engine.*

* **Voxel Buffer Architecture:** Implement a unified `VolumeBuffer` using `Memory<T>` and `System.Runtime.Intrinsics` (SIMD) for zero-copy pixel access and ultra-fast 3D-to-2D interpolation.
* **True MPR & MIP:** Move beyond axial-only viewing. Implement instant Multi-Planar Reconstruction (Sagittal, Coronal, Oblique) and Maximum Intensity Projections (MIP) directly from the memory buffer.
* **Unified Coordinate System:** Standardize on **DICOM LPS (Left-Posterior-Superior)** world coordinates. All landmarks and measurements are stored in millimeters, ensuring consistency across different reconstructions.

---

## Phase 2: "Where Am I?" – Anatomical Awareness & Intelligent Synchronization
*Goal: Implementing a non-intrusive background AI layer that provides anatomical context and automates the alignment of longitudinal studies.*

### 2.1 The Zero-Click Anatomy Engine
Instead of waiting for a user to trigger an analysis, K-pacs.neo utilizes a background worker to create an **Anatomical Voxel Map**.
* **Implementation:** Integration of the **TotalSegmentator** model family (optimized for **ONNX Runtime**).
* **Process:** Upon loading a series, a low-resolution version of the volume is fed into a "Fullbody" or "Organ-Specific" model.
* **Output:** A secondary bit-mask buffer (Label Map) where each voxel corresponds to a specific anatomical ID (e.g., Segment 6 of the Liver, L1 Vertebra, Aortic Arch).
* **Performance:** Utilizing .NET 10's multi-threading, this process runs on the GPU (DirectML) or CPU (Parallel Tasks) without locking the UI.

### 2.2 Context-Aware UI (The "Anatomy Status Bar")
The viewer becomes "spatially aware" of the radiologist's focus.
* **Voxel-to-Atlas Lookup:** As the user moves the mouse or scrolls through slices, the system performs a real-time lookup in the Anatomical Voxel Map.
* **Dynamic Feedback:** The status bar displays the precise location (e.g., *"Position: Right Lower Lobe (Lung) | Segment VII (Liver)"*).
* **Smart ROI:** When a user draws a Region of Interest (ROI), the system automatically suggests a label based on the underlying anatomy, reducing manual tagging.

### 2.3 Intelligent Study Synchronization (Landmark-Link)
This feature solves the "comparison fatigue" when dealing with prior studies from different scanners or with different slice thicknesses.
* **Landmark Detection:** The AI identifies stable anatomical anchor points (Landmarks) in both the current and the prior study:
    * **Superior:** Aortic Arch / Sternal Notch.
    * **Central:** Carina (Tracheal Bifurcation).
    * **Inferior:** Diaphragmatic Crura / Iliac Crest.
* **Piecewise Linear Registration:** K-pacs.neo calculates a transformation matrix for the segments between these landmarks.
* **Automated Scrolling:** Scrolling in the current study triggers a mathematically interpolated jump in the prior study. This ensures that the same anatomical plane is displayed even if the patient's inspiration level or positioning differs.

### 2.4 Technical Architecture for Phase 2
* **Inference Service:** A scoped service managing the `Microsoft.ML.OnnxRuntime` session.
* **Coordinate Transformer:** A utility class to map `ImagePositionPatient` to the `AnatomicalLabelMap` indices.
* **Asynchronous Pipeline:** Utilizing `Channel<T>` to stream DICOM pixel data to the AI engine without blocking the main rendering thread.

---

## Phase 3: "What Is This?" – Feature Extraction & Research
*Goal: Augment the diagnostic process with instant classification and external knowledge.*

* **On-Demand Nodule Analysis:** Implement a "Right-Click to Analyze" feature. Using **MONAI** models, the system performs local feature extraction (e.g., solid vs. subsolid, spiculation, volume doubling time) for lung nodules or lymph nodes.
* **Automated Research Agents (RAG):** Connect K-pacs.neo to medical knowledge bases like **Radiopaedia** or **StatDX**. 
    * **Mechanism:** A Retrieval-Augmented Generation (RAG) pipeline takes AI-extracted features and searches for similar cases and differential diagnoses automatically.
* **Contextual UI Overlays:** Display DDs and management guidelines (e.g., Fleischner Criteria, BI-RADS) as non-intrusive overlays directly in the viewer.

---

## Phase 4: Intelligent Reporting Hub
*Goal: Eliminate manual typing by converting visual findings into structured text.*

* **Findings-to-Text Pipeline:** As the radiologist marks a finding (e.g., "8mm nodule, RUL"), the system creates a structured "Finding Object."
* **LLM-Powered Drafting:** Use a local LLM (via **Ollama** or **Microsoft.Extensions.AI**) to synthesize these findings into a pre-defined report template based on the clinical indication.
* **Dynamic Templates:** The system selects the most appropriate report template by analyzing the DICOM `Requested Procedure Description` and `Reason for Study` tags.

---

## Technical Stack & Dependencies
* **Framework:** .NET 10 (Free Tier)
* **UI:** Avalonia UI (Cross-Platform)
* **DICOM I/O:** fo-dicom
* **AI Inference:** ONNX Runtime (CPU/GPU)
* **LLM Integration:** Microsoft.Extensions.AI / Ollama
* **Math:** System.Numerics (SIMD optimized)