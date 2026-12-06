# Emotion Recognition in Urdu Podcasts

**CS4045 Deep Learning for Perception** — FAST NUCES, Chiniot-Faisalabad Campus  
**Authors:** Zonia Amer, Maidah Nasir  
**Live App:** [Streamlit Web App](https://urdu-podcast-emotions.streamlit.app/?embed=true)

---

## Overview
This project analyzes **50,150 Urdu podcast clips** across **306 episodes** to study:
1. **Text Embeddings:** Comparing `LaBSE` and `multilingual-e5-base` (mean vs. CLS pooling) on cleaned Urdu transcripts.
2. **Emotion Classification (12-class & 7-class):** Addressing severe class imbalance (60.5% neutral) using a PyTorch MLP with **focal loss** and a **square-root class-balanced sampler**.
3. **Human vs. LLM Labels:** Evaluating weak labels from Qwen (7-class) against human annotations (Cohen's $\kappa = 0.175$).
4. **Genre Classification & Time Trends:** Predicting episode genre and analyzing non-neutral emotion trends over 5-minute intervals using permutation tests.

---

## Key Results
| Task | Best Model | Metric (Test) |
| :--- | :--- | :--- |
| **Emotion (12-class, Human)** | `e5-base` (mean) + MLP (Focal Loss + Sqrt Sampler) | **0.190** Macro F1 |
| **Emotion (7-class, Human)** | `e5-base` (mean) + MLP (Sqrt Sampler) | **0.292** Macro F1 |
| **Genre (Episode-level)** | `e5-base` (mean) + Logistic Regression (Avg. Prob.) | **0.620** Macro F1 |

---

## Streamlit App
The best 12-class emotion model is deployed on Streamlit:  
**[https://urdu-podcast-emotions.streamlit.app/?embed=true](https://urdu-podcast-emotions.streamlit.app/?embed=true)**

Upload an episode CSV containing `start_s` and `transcript` columns to generate:
- Per-clip emotion predictions (downloadable as CSV)
- Emotion share per 5-minute bin
- Per-clip emotion timeline
