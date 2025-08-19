# 🧠 Mini-LLM Simulator – Section B: Embeddings & Norms

This notebook dives into how tokens are transformed into dense vector embeddings and how LLMs measure similarity between them — forming the **foundation of attention** and contextual understanding in transformer models.

This is part of the **Mini-LLM Simulator** series: a from-scratch, visual-first walkthrough of how transformer-based LLMs operate internally.

---

## 📌 Section B: Embeddings & Norms

After tokenization (covered in Section A), models must represent each token as a **meaningful vector** in high-dimensional space. This section simulates that process using simple NumPy operations and heatmaps.

> **Paragraph:** The cat sat on the mat. It was sunny outside.  
> **Question:** Where did the cat sit?

---

### ✅ Topics Covered

| Step | Topic | Description |
|------|-------|-------------|
| 8️⃣ | **Embedding Layer Lookup** | Maps token IDs to learned dense vectors |
| 9️⃣ | **L2 Normalization** | Ensures embedding vectors have unit length |
| 🔟 | **🔍 Visualization: Embedding Matrix (Heatmap)** | Shows all embedding values per token |
| 1️⃣1️⃣ | **Context Vector Aggregation** | Mean pooling or attention-based summary of context |
| 1️⃣2️⃣ | **Vector Norms & Similarity** | L1, L2 distances and cosine similarity |
| 1️⃣3️⃣ | **🔍 Visualization: Cosine Similarity Matrix** | Token-by-token similarity map |

---

## 🔧 Requirements

- Python 3.8+
- `numpy`
- `matplotlib`
- `seaborn`

Install dependencies:

```bash
pip install numpy matplotlib seaborn
