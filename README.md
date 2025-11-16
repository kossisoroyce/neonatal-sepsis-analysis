# Neonatal Sepsis Dataset - Feature Distribution Analysis

This project provides comprehensive visualizations and analysis of the African Neonatal Sepsis Dataset from HuggingFace.

## Dataset

- **Source**: [HuggingFace - Electric Sheep Africa](https://huggingface.co/datasets/electricsheepafrica/african-neonatal-sepsis-dataset)
- **File**: sepsis_africa_extra_large_10000.csv
- **Records**: 10,000 neonatal patient records
- **Features**: Multiple clinical, demographic, and laboratory features

## Features

The dataset includes:
- **Demographic Features**: Patient ID, gestational age, birth weight, maternal age
- **Clinical Features**: Delivery mode, APGAR scores, resuscitation needs
- **Laboratory Features**: WBC count, CRP levels
- **Symptoms**: Fever, hypothermia, respiratory distress, poor feeding, lethargy, jaundice
- **Outcomes**: Sepsis status, pathogen type, hospital days, recovery status

## Visualizations

The Jupyter notebook (`sepsis_visualization.ipynb`) provides:

1. **Target Variable Distribution** - Sepsis status distribution and class balance
2. **Numerical Features Distribution** - Histograms and box plots for continuous variables
3. **Categorical Features** - Bar charts for boolean and categorical variables
4. **Correlation Analysis** - Heatmap and correlation with sepsis status
5. **Feature Relationships** - Scatter plots showing key feature interactions
6. **Statistical Tests** - T-tests for feature significance
7. **Clinical Signs Analysis** - Comparison of symptoms between sepsis positive/negative
8. **Summary Statistics** - Grouped statistics by sepsis status

## Setup

### Prerequisites

- Python 3.8 or higher
- pip

### Installation

1. Clone or navigate to the project directory:
```bash
cd neonatal-sepsis-analysis
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

### Usage

1. Start Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `sepsis_visualization.ipynb` in your browser

3. Run all cells to generate visualizations

## Project Structure

```
neonatal-sepsis-analysis/
├── sepsis_africa_extra_large_10000.csv  # Dataset file
├── sepsis_visualization.ipynb            # Main analysis notebook
├── requirements.txt                      # Python dependencies
└── README.md                            # This file
```

## Key Insights

The notebook helps identify:
- Distribution patterns of clinical features
- Correlation between features and sepsis status
- Statistically significant differences between sepsis positive and negative groups
- Clinical signs most associated with sepsis
- Feature relationships and interactions

## Notes

- The dataset contains both positive and negative sepsis cases
- Missing values are handled appropriately in visualizations
- Statistical tests help identify significant features for potential predictive modeling

## License

This project is for educational and research purposes. Please refer to the original dataset license on HuggingFace.
