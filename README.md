# Market Basket Analysis (MBA) 🛒

A comprehensive Market Basket Analysis implementation using Python, featuring transaction clustering, Apriori algorithm, association rules mining, and interactive visualizations.

## 🎯 Project Overview

This project analyzes customer purchase patterns from grocery transaction data to identify:
- Frequently bought product combinations
- Customer segmentation through transaction clustering  
- Strong association rules for product recommendations
- Business insights for cross-selling and promotional strategies

## 🚀 Features

- **Data Processing**: Transaction ID creation, data cleaning, one-hot encoding
- **Machine Learning**: KMeans clustering of customer transactions
- **Association Mining**: Apriori algorithm for frequent itemsets and association rules
- **Advanced Filtering**: Rule filtering by support, confidence, and lift metrics
- **Rich Visualizations**: 
  - Bar charts for top frequent itemsets
  - Heatmaps for item correlations
  - Scatter plots for association rules analysis
  - Interactive 3D plots with Plotly
  - Cluster analysis visualizations
- **Data Persistence**: SQLite database storage
- **Business Intelligence**: CSV exports

## 📁 Project Structure

Market-Basket-Analysis/
├── Market Basket Analysis.ipynb # Main analysis notebook
├── Groceries_dataset.csv # Source dataset
├── market_basket.db # SQLite database (auto-generated)
├── association_rules_filtered.csv # Filtered association rules
├── frequent_itemsets.csv # Frequent itemsets with support
├── onehot_transactions_clustered.csv # Encoded transactions with clusters
├── requirements.txt # Python dependencies
├── README.md # This file
└── .gitignore # Git ignore file



## 🛠️ Installation & Setup

### Prerequisites
- Python 3.7+
- Jupyter Notebook or VS Code with Jupyter extension

### Environment Setup

1. **Clone the repository**
git clone https://github.com/yourusername/market-basket-analysis.git
cd market-basket-analysis



2. **Create virtual environment**
python -m venv env



3. **Activate environment**
- **Git Bash**: `source ./env/Scripts/activate`
- **PowerShell**: `.\env\Scripts\Activate.ps1`
- **CMD**: `.\env\Scripts\activate.bat`

4. **Install dependencies**
pip install -r requirements.txt


## 📊 Usage

1. **Run the analysis**
   - Open `Market Basket Analysis.ipynb` in Jupyter or VS Code
   - Execute all cells sequentially

2. **Generated outputs**
   - SQLite database: `market_basket.db`
   - CSV exports for Power BI visualization
   - Interactive plots and visualizations


### Recommended Visuals:
- Bar chart: Top itemsets by support
- Scatter plot: Support vs Confidence (sized by Lift)
- Cluster distribution charts
- Interactive slicers for filtering rules

## 🔧 Technical Stack

- **Python Libraries**: pandas, numpy, matplotlib, seaborn, scikit-learn, mlxtend, plotly
- **Database**: SQLite
- **Visualization**: matplotlib, seaborn, plotly
- **Business Intelligence**: Power BI integration
- **Development**: Jupyter Notebook, VS Code

## 📋 Dependencies

pandas>=1.4.4
matplotlib>=3.5.2
seaborn>=0.11.2
mlxtend>=0.23.4
scikit-learn>=1.1.0
plotly>=5.0.0
numpy>=1.21.0
ipykernel>=6.0.0



## 🎯 Key Insights

The analysis provides:
- **Customer Segmentation**: 3 distinct transaction clusters based on buying patterns
- **Product Associations**: High-confidence rules for product recommendations
- **Business Metrics**: Support, confidence, and lift values for strategic decisions
- **Visual Analytics**: Comprehensive charts for data-driven insights

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

