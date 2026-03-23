# smart-crop-advisory-system
Agricultural Crop Profit Prediction and Advisory System using Machine Learning, Deep Learning, and Explainable AI

# Smart Crop Advisory System

Agricultural Crop Profit Prediction and Advisory System using Machine Learning, Deep Learning, and Explainable AI.

## Overview
An end-to-end intelligent system that predicts crop profitability and generates 
state-wise crop advisories by fusing Indian crop yield data with mandi market 
price signals.

## Key Features
- Dual dataset fusion: Crop Yield (1997–2015) + Mandi Prices (2023–2025)
- Classical ML: Ridge, Random Forest, ExtraTrees with GridSearchCV tuning
- Deep Learning: Embedding Net, LSTM Forecaster, Multi-Task Neural Network
- Explainable AI: SHAP, LIME, ALE, DeepExplainer, t-SNE
- Novel Composite Score Index (profit + risk + stability + market penetration)
- Season-aware and variety-level crop ranking
- XAI-driven plain-language crop advisory for all Indian states

## Tech Stack
- Python, Pandas, NumPy
- Scikit-learn, PyTorch
- SHAP, LIME, PyALE
- Matplotlib, Seaborn

## Dataset
- Crop Yield India: 575,879 rows across 1997–2015
- Mandi Price India: State, District, Market, Variety, Grade, Min/Max/Modal Price

## Results
| Model | Type |
|---|---|
| Ridge | Classical ML |
| Random Forest | Classical ML |
| ExtraTrees | Classical ML |
| Embedding Net | Deep Learning |
| LSTM Forecaster | Deep Learning |
| Multi-Task Net | Deep Learning |

## How to Run
1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Add your dataset CSV files to the root folder
4. Run `crop_profitability.ipynb` top to bottom

## Author
**Diyasadineni** — Computer Science, Chennai, India


