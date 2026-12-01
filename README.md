# Food Delivery Logistics & Late Delivery Analysis

An analytical data science project aimed at exploring, cleaning, and visualizing food delivery performance dataset to pinpoint operational bottlenecks causing late deliveries.

## 📊 Key Findings & Insights
- **Primary Bottleneck:** Total `DeliveryTimeMin` is strongly correlated with delivery delays ($r = 0.73$).
- **Distance Impact:** Long-distance deliveries ($> 5	ext{ km}$) are significantly more prone to delays ($r = 0.72$ correlation with total delivery time).
- **External Factors:** High traffic levels increase late delivery occurrences to **87.6%** compared to only **54.9%** during low traffic.
- **Weather Impacts:** Rainy weather conditions result in late deliveries in **86.6%** of cases.

## 🛠️ Project Structure
- `food_delivery_orders_synthetic.csv`: Raw delivery dataset.
- `Food_Delivery_Analysis.ipynb`: Main interactive data cleaning and EDA Jupyter notebook.
- `README.md`: Project summary and documentation.

## 🚀 Technologies Used
- **Python** (Pandas, NumPy)
- **Data Visualization** (Seaborn, Matplotlib)
- **Statistical Methods** (IQR Outlier Filtering, Correlation Matrices)
