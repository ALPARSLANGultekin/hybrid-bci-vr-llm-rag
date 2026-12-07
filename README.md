# Hybrid BCI-VR Framework: Domain-Adaptive EEG Decoding & LLM-RAG Proactive Adaptation

[![DOI](https://img.shields.io/badge/DOI-10.36287%2Fsetsci.26.24.0151-blue)](https://doi.org/10.36287/setsci.26.24.0151)
[![Conference](https://img.shields.io/badge/ICEEECS%202026-SETSCI%20Vol.%2026-informational)](https://www.set-science.com/p/proceedings-of-the-3rd-international-conference-on-advances-in-electrical-electronics-energy-and-computer-sciences)

> **M.Sc. Thesis Project** — Artificial Intelligence, Erzurum Technical University

A closed-loop, 3-layer neuroadaptive Virtual Reality (VR) framework that combines domain-adaptive EEG deep learning, multi-method Explainable AI (XAI), cross-domain VR transfer, and an LLM+RAG agent to proactively adapt Unity 3D environments in real time.

---

## System Architecture

![Hybrid BCI-VR System Architecture](architecture.png)

---

## Core Modules

1. **EEG Decoding & Domain Adaptation**
   - **Motor Imagery (PhysioNet EEGMMIDB):** `EEGNet + DANN` (109 subjects, 64 ch, 160 Hz, L/R hand imagery).
   - **Cognitive Stress Proxy (DEAP):** `ShallowConvNet` (32 subjects, 32 ch, 128 Hz, high arousal / low valence).
   - **Cross-Domain VR Transfer (VREEG):** Evaluated under strict Leave-One-Subject-Out Cross-Validation (LOSO-CV).
2. **Physiology-Based Channel Selection & XAI**
   - Validated with 5 XAI methods (**SHAP, Integrated Gradients, LRP, Occlusion, PFI**), reducing 64 channels to **7 motor channels** (`C3, C4, Cz, FC3, FC4, CP3, CP4`).
3. **LLM + RAG Proactive VR Adaptation**
   - Uses temporal context (`t-2, t-1, t`) and a RAG knowledge base to dynamically adjust **fog, lighting, and difficulty** in **Unity 3D** via JSON over TCP/IP (`localhost:50000`).

---

## Key Results

| Task / Dataset | Model / Protocol | Accuracy | Metric |
| :--- | :--- | :---: | :---: |
| **Motor Imagery (PhysioNet)** | EEGNet + DANN | **91.11%** | $\kappa = 0.822$ |
| **Stress Detection (DEAP)** | ShallowConvNet | **84.34%** | $\kappa = 0.678$ |
| **VR Transfer (VREEG)** | Cross-Domain (LOSO-CV) | **73.87%** | LOSO |

---

## Publication

**Sanal Gerçeklik Tabanlı Beyin-Bilgisayar Arayüzlerinde Alan Uyarlamalı Derin Öğrenme ve LLM-RAG Destekli Proaktif Çevresel Adaptasyon**  
*Proceedings of the 3rd International Conference on Advances in Electrical, Electronics, Energy, and Computer Sciences (ICEEECS 2026)*, SETSCI Conference Proceedings, Vol. 26, pp. 151–155, 2026.  
🔗 **DOI:** [10.36287/setsci.26.24.0151](https://doi.org/10.36287/setsci.26.24.0151)

---

## Tech Stack
`Python` · `PyTorch` · `TensorFlow/Keras` · `XAI (SHAP/IG/LRP)` · `LLM & RAG` · `Unity 3D (C#)` · `TCP/IP`
