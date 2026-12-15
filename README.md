# 👗 DressMe: AI Fashion Platform

> An AI platform that recommends missing items for an outfit, scores outfits, and finds similar garments from a photo.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

![Demo](docs/demo.gif)
<!-- Ajoute un GIF ou une capture d'écran dans docs/ -->

## ✨ Features

- **Item recommendation**: suggests the missing piece of an outfit
- **Visual search**: upload a photo and get the 5 most similar garments, with reverse image shopping via SerpAPI
- **Outfit scoring**: scores an outfit out of 10, detects the odd item and suggests the 3 best swaps
- **LLM explanations**: results explained in natural language with Qwen2.5

## 🧠 How it works

### 1. Item recommendation
- Clothing photos are represented with multimodal embeddings (frozen OpenCLIP)
- An RQ-VAE + Mini-GPT model with constrained decoding is compared against a CLIP baseline
- Soft rules and re-ranking refine the results
- Evaluated on **467 outfits and 653 items**, split **by outfit** to avoid data leakage

### 2. Visual search
`User photo → FashionCLIP embedding → FAISS retrieval → attribute extraction → strict filters (type, color, sleeve) → multi-modal scoring → top-5 ranking`

### 3. Outfit scoring
CLIP fine-tuned on synthetic outfit data.

### 4. LLM explanations
Scores and prices are computed in Python. The LLM (Qwen2.5) only writes the justification, which limits hallucinations.

## 🏗️ Architecture

```
[Architecture diagram here: docs/architecture.png]
```

## 📊 Results

| Model | [Metric] | [Metric] |
|---|---|---|
| CLIP baseline | [..] | [..] |
| RQ-VAE + Mini-GPT | [..] | [..] |

## 🛠️ Tech stack

Python · PyTorch · OpenCLIP / FashionCLIP · Hugging Face · FAISS · FastAPI · SerpAPI · Pandas · NumPy

## 🚀 Getting started

```bash
# 1. Clone
git clone https://github.com/rihab-belhadj/DressMe.git
cd DressMe

# 2. Virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install
pip install -r requirements.txt

# 4. Configure
cp .env.example .env             # then fill in your keys

# 5. Run the API
uvicorn src.main:app --reload
```

API docs available at `http://localhost:8000/docs`.

## 📁 Project structure

```
DressMe/
├── src/
├── notebooks/
├── docs/
├── requirements.txt
└── README.md
```

## 👥 Team & context

Academic project at ESPRIT (Sep – Nov 2026).
Contributors: [names with links to their GitHub profiles]

## 📄 License

MIT
