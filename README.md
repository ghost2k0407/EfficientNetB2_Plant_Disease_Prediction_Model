
# 🌾 Rice Leaf Disease Prediction using ViT

This project leverages image classification and retrieval using ViT and CLIP for detecting and understanding rice leaf diseases. The system classifies the disease, retrieves visually similar samples, and integrates with an LLM for personalized agricultural suggestions.

---

## 📁 Project Structure

```
.
├── Model_Train.ipynb             # Train ViT model for rice leaf disease classification
├── Model_Prediction.ipynb        # Perform inference with trained model
├── cliptrainmodel.ipynb          # Encode and index dataset images using CLIP + FAISS
├── retrieval_of_images.ipynb     # Retrieve top-5 similar images using FAISS + CLIP
└── README.md                     # Project overview and usage
```

---

## 📦 Dataset

Used: [New Plant Diseases Dataset] (https://www.kaggle.com/datasets/dedeikhsandwisaputra/rice-leafs-disease-dataset)

- 10 classes of plant diseases (focus: rice leaf diseases)
- Custom dataset preprocessing applied
- Balanced training and test split

---

## 🔍 Core Features

### ✅ 1. Disease Classification
- **Model:** Vision Transformer (ViT)
- **Output:** Predicted disease + confidence

### 🔁 2. Image Similarity Retrieval
- **Model:** CLIP (ViT-B/32)
- **Library:** FAISS for nearest neighbor search
- **Output:** Top 5 visually similar images from database

### 🤖 3. LLM Recommendation (Optional)
- Structured prompt to an LLM for personalized agricultural advice based on:
  - Predicted disease
  - Retrieved similar images

---

## 🛠️ Requirements

```
torch
transformers
faiss-cpu
Pillow
matplotlib
scikit-learn
googletrans==4.0.0rc1
```

Use the following to install:

```
pip install -r requirements.txt
```

---

## 🚀 How to Run

### 1. Train ViT Model
```
Open Model_Train.ipynb → run all cells
```

### 2. Encode Dataset with CLIP
```
Open cliptrainmodel.ipynb → generate and save FAISS index
```

### 3. Retrieve Similar Images
```
Open retrieval_of_images.ipynb → upload input image and get top 5 similar
```

### 4. Predict and Explain
```
Open Model_Prediction.ipynb → load trained model → classify and optionally query LLM
```

---

## 🌐 Deployment Plan (Optional)

Can be integrated into a FastAPI backend with:
- `POST /classify` → classification
- `POST /retrieve` → retrieve similar images
- `POST /recommend` → send prompt to Gemini LLM
- Optional multilingual support (Tamil, Telugu, Kannada, Malayalam)

---

## 📸 Sample Output

- **Prediction:** Bacterial leaf blight (confidence: 98.2%)
- **Top 5 Similar:** Shown using FAISS
- **LLM Response:** Explanation + Suggestions

---

## 👨‍💻 Author

**Bharath Kumar**
