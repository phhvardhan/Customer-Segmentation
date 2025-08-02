
# Customer Segmentation Using Machine Learning in R

A mini-project demonstrating customer segmentation using unsupervised machine learning (K-means clustering) in R. The project analyzes customer behavior data to identify key segments for targeted marketing and business decisions.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Running the Project](#running-the-project)
- [Results](#results)
- [Team](#team)
- [References](#references)

## Project Overview

This project leverages K-means clustering to segment customers based on demographic and spending data. The approach helps businesses tailor their offerings and strategies for different customer groups.

**Tech Stack:**  
- R (Plotrix, GridExtra, FactoExtra, NbClust)  
- Python (for additional data wrangling, if required)  
- Jupyter/Colab Notebooks

## Features

- Data preprocessing and visualization
- Multiple clustering algorithms (Elbow, Silhouette, Gap Statistic)
- Automated analysis pipeline (script & notebook)
- Professional reports and presentation slides

## Project Structure

```
.
├── README.md
├── .gitignore
├── requirements.txt
├── data/
├── src/
├── docs/
├── reports/
└── reports/figures/
```

## Getting Started

**Requirements:**
- R 4.x
- Required R packages: Plotrix, GridExtra, FactoExtra, NbClust
- Python 3.x (optional), Jupyter

**Setup:**
```bash
git clone https://github.com/yourusername/customer-segmentation-ml-r.git
cd customer-segmentation-ml-r
pip install -r requirements.txt
```
**Install R packages:**
```r
install.packages(c("plotrix", "gridExtra", "factoextra", "NbClust"))
```

## Running the Project

1. Open `src/Mini_Project_2.ipynb` or `src/mini_project_2.py`.
2. Place your dataset in the `data/` folder.
3. Follow instructions in the notebook/script to preprocess, visualize, and segment the data.

## Results

- Customer segments visualized as clusters.
- Recommendations for targeted marketing based on clusters.

## Team

- N. Srikar
- P. Divyagandh
- P. Hema Harsha Vardhan
- Nitin Ancha

## References

- [Mall Customers Segmentation Using Machine Learning](https://towardsdatascience.com/mall-customers-segmentation-using-machine-learning-274ddf5575d5)
- [Neptune.ai Blog](https://neptune.ai/blog/customer-segmentation-using-machine-learning)
