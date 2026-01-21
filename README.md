# Machine Learning Analysis of Social Networks: Les Misérables

The project applies machine learning techniques to analyze the social interaction network of characters from *Les Misérables* by Victor Hugo, focusing on predicting the strength of social ties using only structural network features.

---

## Usage

To run the system, execute the following command from the project root:

```bash
jupyter notebook main.ipynb
```

---
## Technologies Used

- Python  
- NetworkX  
- scikit-learn  
- imbalanced-learn (SMOTE)  
- NumPy / Pandas  


---
## Project Overview

Social Network AnalysiS is used to model character interactions as a weighted graph, where:
- **Nodes** represent characters  
- **Edges** represent co-occurrences  
- **Weights** indicate interaction strength  

The main objective is to determine whether a character’s structural position in the network is sufficient to predict:
- Strong vs. weak social ties  
- Narrative importance of characters  

This work follows the methodology proposed by Masías et al. (2016), adapting it to a literary network context.

---

## Dataset

- **Source:** Moreno Les Misérables network (KONECT)
- **Nodes:** 77 characters  
- **Edges:** 254 weighted, undirected connections  
- **Weights:** Frequency of co-occurrence in the novel  

---

##  Methodology

### Target Definition
- The median edge weight is used as a threshold:
  - **Strong ties:** weight > median  
  - **Weak ties:** weight ≤ median  

### Feature Extraction
For each pair of connected characters:
- Degree Centrality  
- Betweenness Centrality  
- Closeness Centrality  
- Hub Score  
- Authority Score  

---

## Machine Learning Models

The following classifiers were implemented using **scikit-learn**:
- Naive Bayes  
- Neural Network  
- K-Nearest Neighbors (KNN)  
- Decision Tree  
- Random Forest  

### Evaluation Strategy
- 10-fold cross-validation
- Metrics:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - ROC AUC
  - Matthews Correlation Coefficient (MCC)

---

## Results

- **Best Accuracy & MCC:** Decision Tree  
- **Best ROC AUC:** Random Forest  

Tree-based models outperformed others, showing strong ability to capture non-linear relationships between centrality measures.

Statistical validation using Shapiro–Wilk and ANOVA tests confirmed that performance differences among classifiers are statistically significant (p < 0.05).

### **Top Characters Predicted by the Model**

| ID | Name | Role in the Novel |
| :--- | :--- | :--- |
| **11** | **Jean Valjean** | The protagonist and central figure of the story. |
| **59** | **Gavroche** | The brave street urchin; a key figure in the June Rebellion. |
| **56** | **Marius** | The young revolutionary and romantic lead (Cosette's love interest). |
| **24** | **Fantine** | The tragic mother of Cosette; her story drives the first part of the book. |
| **63** | **Éponine** | Thénardier's daughter; a tragic figure unrequitedly in love with Marius. |
| **65** | **Courfeyrac** | A central member of the "Friends of the ABC" revolutionaries. |

---


