# Zomato Restaurant Data Analysis

This project performs exploratory data analysis (EDA) on a dataset of restaurants listed on Zomato. It aims to uncover insights about restaurant types, customer preferences, online ordering trends, and rating distributions.

## 📊 Project Overview

The analysis includes:
- Cleaning and preprocessing the dataset
- Visualizing restaurant types and their popularity
- Analyzing customer voting patterns
- Understanding the impact of online ordering on ratings
- Exploring cost distribution for two people
- Identifying top-rated and most-voted restaurants

## 🛠️ Tech Stack

- **Python**
- **Pandas** – Data manipulation
- **NumPy** – Numerical operations
- **Matplotlib** & **Seaborn** – Data visualization

## 📁 Dataset

The dataset used is `Zomato-data-.csv`, which includes the following columns:
- `name`: Restaurant name
- `online_order`: Whether online ordering is available
- `book_table`: Whether table booking is available
- `rate`: Customer rating
- `votes`: Number of votes
- `approx_cost(for two people)`: Approximate cost for two people
- `listed_in(type)`: Type/category of restaurant

## ⚙️ Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/zomato-eda.git
   cd zomato-eda
   ```

2. Install dependencies:


pip install pandas numpy matplotlib seaborn


Place the Zomato-data-.csv file in the project directory.

🚀 Usage
Run the script using:

python zomato_analysis.py

This will:

Clean the rating column
Display summary statistics
Generate various plots (count plots, histograms, box plots, heatmaps)
Print insights such as the most voted restaurant
📈 Visualizations
Count plot of restaurant types
Line plot of total votes per restaurant type
Histogram of rating distribution
Box plot comparing ratings for online vs offline orders
Heatmap of restaurant type vs online ordering availability
🏆 Key Insights
Most restaurants fall under a few popular categories like Buffet and Delivery.
Online ordering has a noticeable impact on ratings.
Certain restaurants receive significantly more votes, indicating popularity.
👨‍💻 Author
Hritik Saini – Sr Analyst / Software Engineer
Feel free to connect or contribute!

📄 License
This project is open-source and available under the MIT License.
