# Name Matching System

## Executive Summary
This project demonstrates an intelligent **Name Similarity Matching System** that identifies and ranks similar names from a dataset when a user provides a name input.  
It applies **Sentence Transformers** and **cosine similarity** to measure the closeness between names, showcasing practical Natural Language Processing (NLP) and data-matching capabilities.

---

## Objective
Develop a name-matching system that finds the most similar names from a dataset using feature extraction and similarity scoring.

### Expected Output
- **Best Match:** Closest name with the highest similarity score.  
- **Ranked List:** Other similar names displayed in descending order of similarity.

---

## Project Architecture
```bash
Name_Matching_System/
│
├── Name_Similarity_Matches.ipynb   # Implementation notebook
├── names.csv                       # Dataset of 800+ sample names
└── README.md                       # Project documentation
```

---

## Workflow Overview

### Step 1: Data Preparation
- Loaded a dataset (`names.csv`) containing over 800 unique names.
- Preprocessed data by converting names to lowercase and removing special characters.

### Step 2: Feature Extraction
- Used a **Sentence Transformer** model (`all-MiniLM-L6-v2`) to encode all names into numerical embeddings.
- Each name is represented as a 384-dimensional vector for semantic comparison.

### Step 3: Similarity Computation
- Calculated **cosine similarity** between user input and dataset embeddings.
- Ranked names from highest to lowest similarity.

### Step 4: Matching Threshold
- Defined a minimum threshold (`0.60`) for meaningful matches.
- Only names above this threshold are shown as similar.

### Step 5: Result Display
The system returns:
1. The **Best Match** with similarity score.
2. A **Ranked List of All Similar Names**.

---

## Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/name-matching-system.git
cd name-matching-system
```

### 2. Create Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate     # Mac/Linux
```

### 3. Install Dependencies
```bash
pip install pandas torch sentence-transformers
```

### 4. Run the Notebook
```bash
jupyter notebook Name_Similarity_Matches.ipynb
```

---

## Sample Input & Output

### **User Input**
```
Enter a name to find similar matches: Geetha
```

### **System Output**
```
✅ Computed similarity for 824 names.
```

**Best Match:**
```
Geetha  (Score: 1.00)
```

**All Similar Names:**
| Rank | Name | Similarity Score |
|------|------|------------------|
| 1 | Geetha | 1.00 |
| 2 | Geethaa | 0.93 |
| 3 | Geethika | 0.84 |
| 4 | Geetaa | 0.80 |
| 5 | Geetanjali | 0.68 |
| 6 | Geetha Das | 0.64 |
| 7 | Geetha Devi | 0.63 |
| 8 | Getha | 0.61 |

---

## Summary of Results
✅ Data cleaned & preprocessed  
✅ SentenceTransformer model used for feature embedding  
✅ Cosine similarity applied for name matching  
✅ Outputs ranked names with similarity scores  

---

## Technologies and Concepts Used
| Category | Description |
|-----------|-------------|
| **Programming Language** | Python 3.11 |
| **Framework** | Jupyter Notebook |
| **Libraries** | pandas, torch, sentence-transformers |
| **Concepts Applied** | NLP embeddings, cosine similarity, string similarity |

---

## Deliverables
- Jupyter Notebook: `Name_Similarity_Matches.ipynb`  
- Dataset: `names.csv`  
- Documentation: `README.md`  

---

## Version and License
**Version:** 1.0 (October 2025)  
**License:** MIT License  

---

## Author
**Somisetti Leelavathi**  
📧 [leelavathisomisetti79@gmail.com](mailto:leelavathisomisetti79@gmail.com)  
💼 GitHub: [leela2003](https://github.com/leela2003)

---

© 2025 Somisetti Leelavathi | All Rights Reserved
