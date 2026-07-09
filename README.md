# E-commerce Customer Segmentation using K-Means

A data science project that applies unsupervised machine learning to group online retail customers based on their buying habits using RFM (Recency, Frequency, Monetary) metrics. 

##  Business Problem
Online retailers struggle to target marketing efforts efficiently. By segmenting customers into distinct behavioral groups, marketing teams can run highly targeted email campaigns, improve customer retention, and maximize ROI.

## Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
* **Environment:** Google Colab / Jupyter Notebooks

##  Key Results & Insights
After evaluating the dataset using the **Elbow Method**, I determined that **4 distinct customer segments** provided the most actionable business insights:

| Segment Name | Recency (Avg) | Frequency (Avg) | Monetary (Avg) | Marketing Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **Champions** | 12 days | 28 times | \$3,400 | Reward programs, early access to new arrivals |
| **Regulars** | 40 days | 8 times | \$600 | Monthly newsletters, product recommendations |
| **New Big Spenders** | 4 days | 2 times | \$1,200 | Welcome series, high-value upsell offers |
| **At Risk / Lost** | 250 days | 1 time | \$45 | Win-back discount emails, feedback surveys |

##  Visualizations
### The Elbow Method
Used to determine the optimal number of clusters ($k=4$) by plotting the Sum of Squared Errors (SSE) against cluster counts.

![Elbow Plot](elbow_plot.png)

### Customer Clusters
A pairplot showing how the K-Means algorithm separated the customer segments across Recency, Frequency, and Monetary values.

![Cluster Pairplot](cluster_pairplot.png)

##  How to Run Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
