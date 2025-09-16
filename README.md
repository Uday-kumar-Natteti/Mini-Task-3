# 📊 Netflix Data Visualization Project

## 📌 Overview
This project explores and visualizes the **Netflix Movies & TV Shows Dataset** from Kaggle.  
The goal is to understand Netflix’s content distribution, release trends, country contributions, and rating patterns using **Seaborn** and **Matplotlib**.

---

## 📂 Dataset
- **Source**: [Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows)  
- **File Used**: `netflix_titles.csv`  
- **Entries**: ~8,800  
- **Features**:
  - `type`: Movie / TV Show  
  - `title`, `director`, `cast`  
  - `country`, `release_year`, `date_added`  
  - `rating`, `duration`, `listed_in`, `description`

---

## ⚙️ Project Setup
### 1. Upload Dataset
```python
from google.colab import files
uploaded = files.upload()  # Upload netflix_titles.csv
```

Or mount Google Drive:
```python
from google.colab import drive
drive.mount('/content/drive')
df = pd.read_csv('/content/drive/MyDrive/netflix_titles.csv')
```

### 2. Install & Import Libraries
```python
!pip install seaborn matplotlib pandas numpy

import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')
```

---

## 📊 Visualizations

### 🔹 Seaborn Charts
1. **Count Plot** – Movies vs TV Shows distribution  
2. **Box Plot** – Release year by content type  
3. **Violin Plot** – Release year density distribution  
4. **Heatmap** – Content addition patterns by year/month  
5. **Swarm Plot** – Rating distribution analysis  

### 🔹 Matplotlib Charts
6. **Pie Chart** – Content type percentages  
7. **Line Plot** – Content addition trend over years  
8. **Histogram** – Release year distribution  
9. **Horizontal Bar Chart** – Top countries by content volume  
10. **Scatter Plot** – Release year vs addition year  

---

## 📈 Key Insights
- Netflix has **more movies than TV shows**.
- A **sharp increase in content** after 2015.
- **Most shows are recent** (2010 onwards).
- **United States** contributes the most content.
- Some **seasonal trends** exist in content addition.

---

## 📂 Repository Structure
```
netflix-data-visualization/
├── Netflix_Data_Visualization.ipynb   # Colab Notebook
├── netflix_titles.csv                 # Dataset file
├── images/                            # Saved charts
│   ├── seaborn_plots/
│   │   ├── countplot.png
│   │   ├── boxplot.png
│   │   ├── violinplot.png
│   │   ├── heatmap.png
│   │   └── swarmplot.png
│   └── matplotlib_plots/
│       ├── piechart.png
│       ├── lineplot.png
│       ├── histogram.png
│       ├── barplot.png
│       └── scatterplot.png
└── README.md                          # Project documentation
```

---

## 🚀 How to Run
1. Open the notebook in **Google Colab**.
2. Upload or mount the dataset.
3. Run each visualization cell to generate plots.
4. Save plots with:
   ```python
   plt.savefig('plot_name.png', dpi=300, bbox_inches='tight')
   ```

---

## ✅ Deliverables
- 1x **Google Colab Notebook** (`.ipynb`)  
- 1x **Dataset CSV**  
- 10x **Plots (PNG format)**  
- 1x **README.md** with description, insights & screenshots  

---

## 📌 Author
👨‍💻 Developed by *Uday Kumar Natteti*  
📅 2025  
