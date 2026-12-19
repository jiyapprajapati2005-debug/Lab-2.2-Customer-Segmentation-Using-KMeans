# Lab-2.2-Customer-Segmentation-Using-KMeans
A Python-based Customer Segmentation project using K-Means Clustering to analyse credit card customer behaviour. The project groups customers into four clusters based on balance, purchases, cash advances, credit limits, payments, and tenure. It uses StandardScaler and the Elbow Method to identify suitable clusters.

- This project demonstrates the application of Machine Learning in customer segmentation using the K-Means Clustering algorithm.

- The analysis uses a credit card customer dataset containing **8,950 records and 18 variables**.

- The main objective is to identify different customer groups based on their credit card usage patterns and financial behaviour.

- Six important features were selected for customer segmentation:
  - Balance
  - Purchases
  - Cash Advance
  - Credit Limit
  - Payments
  - Tenure

- The StandardScaler technique was applied to standardise numerical features before performing clustering.

- The Elbow Method was used to identify a suitable number of clusters by analysing the inertia values for different cluster numbers.

- Based on the selected approach, the K-Means algorithm was implemented with **four customer clusters**.

- The cluster analysis produced the following important findings:

  - **Cluster 0 – High Balance Customers:** Customers have relatively high balances, purchases and credit limits. They can be targeted with premium credit card products and lifestyle benefits.

  - **Cluster 1 – Regular Credit Card Users:** Customers demonstrate moderate balances and purchase activity. They can be offered standard rewards, cashback and suitable credit card benefits.

  - **Cluster 2 – High-Value Customers:** This group has the highest average purchases and payments. These customers can be treated as valuable customers and offered premium services, exclusive rewards and personalised benefits.

  - **Cluster 3 – Low Engagement Customers:** This group has lower average purchases and payments and the shortest average tenure of approximately 7.42 months. Re-engagement campaigns and onboarding offers can help improve customer activity.

- The project also demonstrates how customer segmentation can support personalised marketing strategies and customer relationship management.

- The analysis highlights that different customer groups have different spending habits, payment patterns and credit requirements.

- Businesses and financial institutions can use these insights to design targeted offers, improve customer engagement and develop suitable financial products.

- The project provided practical knowledge of Python, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.

- However, the analysis has certain limitations, including the selection of only six features and the use of a fixed four-cluster solution.

- Future improvements can include:
  - Applying PCA for dimensionality reduction.
  - Comparing K-Means with other clustering algorithms.
  - Evaluating clusters using Silhouette Score.
  - Including additional customer behaviour variables.
  - Developing more accurate personalised marketing strategies.

- Overall, this project demonstrates how unsupervised Machine Learning can convert customer transaction data into meaningful segments and support data-driven decisions in the banking and FinTech industries.
