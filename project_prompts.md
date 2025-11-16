# Project Prompts Log

This document contains all the prompts and requests made during the Neonatal Sepsis Analysis project.

---

## Session Date: November 16, 2025

### Prompt 1: Initial Project Setup (3:37 PM UTC)

**User Request:**
```
We are starting out a project. The aim of this project is to create a python notebook 
that helps us visualise the distribution of features within a neo-natal sepsis dataset. 
Let us pull and work on it: 
https://huggingface.co/datasets/electricsheepafrica/african-neonatal-sepsis-dataset/resolve/main/sepsis_africa_extra_large_10000.csv
```

**Action Taken:**
- Created project directory structure at `/home/kossiso-royce/CascadeProjects/neonatal-sepsis-analysis`
- Downloaded the dataset from HuggingFace (10,000 records, 29 features)
- Created comprehensive Jupyter notebook `sepsis_visualization.ipynb` with 24 cells covering:
  - Data loading and overview
  - Target variable distribution
  - Numerical features distribution (histograms and box plots)
  - Categorical and boolean features visualization
  - Correlation analysis with heatmap
  - Feature relationships (scatter plots)
  - Statistical significance tests (T-tests)
  - Clinical signs comparison
  - Summary statistics by sepsis status
- Created `requirements.txt` with necessary Python dependencies
- Created `README.md` with project documentation

**Deliverables:**
- `sepsis_visualization.ipynb` - Main analysis notebook
- `sepsis_africa_extra_large_10000.csv` - Dataset (1.55 MB)
- `requirements.txt` - Python dependencies
- `README.md` - Project documentation

---

### Prompt 2: Resume After System Freeze (3:43 PM UTC)

**User Request:**
```
You got interrupted by a system freeze. pick up from where you left off.
```

**Action Taken:**
- Continued adding cells to the Jupyter notebook
- Completed the notebook creation with all remaining visualization cells
- Verified all files were properly created
- Tested dataset loading and library availability
- Confirmed dataset properties: 10,000 rows, 29 columns, 71.1% sepsis positive rate

---

### Prompt 3: Explain Code for Beginners (4:32 PM UTC)

**User Request:**
```
Please explain this for a beginner: 
[Correlation matrix code from cell 14 of the notebook]
```

**Action Taken:**
- Provided detailed beginner-friendly explanation of the correlation matrix code
- Broke down each step with:
  - What the code does
  - Why it's necessary
  - Real-world examples
  - Explanation of correlation values (-1 to +1)
  - Visual interpretation guide (color meanings in heatmap)
- Explained each parameter of the seaborn heatmap function
- Provided practical example of how to interpret the results

**Topics Covered:**
- Creating working copies of dataframes
- Converting boolean values to integers
- Converting categorical target variable to numeric
- Selecting numeric columns for correlation
- Calculating correlation matrices
- Creating and customizing correlation heatmaps
- Interpreting correlation values and visualizations

---

### Prompt 4: Extract Project Prompts (5:19 PM UTC)

**User Request:**
```
Extract all the prompts we have used in this project and put them in a document
```

**Action Taken:**
- Created this document (`project_prompts.md`)
- Documented all user requests chronologically
- Included timestamps and context
- Summarized actions taken for each prompt
- Listed deliverables and outcomes

---

## Project Summary

**Total Prompts:** 4
**Project Duration:** ~1 hour 42 minutes
**Files Created:** 5 files
  1. sepsis_visualization.ipynb (Jupyter notebook)
  2. sepsis_africa_extra_large_10000.csv (Dataset)
  3. requirements.txt (Dependencies)
  4. README.md (Documentation)
  5. project_prompts.md (This file)

**Key Technologies Used:**
- Python (pandas, numpy, matplotlib, seaborn, scipy)
- Jupyter Notebook
- Statistical analysis (T-tests, correlations)
- Data visualization

**Dataset Characteristics:**
- Source: HuggingFace - Electric Sheep Africa
- Records: 10,000 neonatal patients
- Features: 29 clinical, demographic, and laboratory variables
- Target: Sepsis status (71.1% positive rate)

---

## Notes

- All code is beginner-friendly with extensive comments
- Visualizations use modern color schemes and clear labeling
- Statistical tests included for feature significance
- Project follows best practices for data science notebooks
- All dependencies documented for reproducibility
