Customer Segmentation & Revenue
Optimization
ABC Retail Pvt. Ltd. | Retail Analytics | Unsupervised Learning
April 2025
1. Executive Summary
ABC Retail Pvt. Ltd. has been experiencing stagnant revenue growth despite rising customer
acquisition costs. This project applies K-Means clustering and RFM analysis to segment 1,000
customers into four distinct groups, enabling targeted marketing, improved retention, and efficient
resource allocation. The best model achieved a Silhouette Score of 0.51, confirming well-separated
and business-interpretable clusters.
2. Problem Definition
Business Problem
• Stagnant revenue despite increasing customer acquisition spend
• Generic, one-size-fits-all marketing campaigns with low ROI
• High-value customers not being identified or retained
• No systematic way to detect customers at risk of churning
Key Objectives
• Segment customers into 3–5 meaningful groups based on purchasing behaviour
• Profile each segment with a clear business label and interpretation
• Identify top features that influence customer value
• Provide actionable, segment-specific marketing strategies
• Build a reusable segmentation framework for monthly refresh
3. Dataset Description
Dataset Attribute Details
Total Customers 1,000
Total Features 7 (5 numeric, 1 ID, 1 hidden label)
Key Features
Annual Income, Total Spend, Purchase
Frequency, Avg Basket Value, Last Purchase
DaysMissing Values None
Target Variable Cluster label (derived — unsupervised)
Date Range / Source Synthetic retail dataset
4. Methodology & Data Preprocessing
Data Preprocessing
• No missing values — dataset was clean and ready to use
• Outlier audit using IQR method — outliers retained as they represent genuine behaviour
• Feature Engineering: Created Spend-to-Income Ratio and Revenue per Visit
• Scaling: StandardScaler applied so all features have equal weight in clustering
Modelling Approach
• Elbow Method and Silhouette Score used to determine optimal k=4 clusters
• K-Means Clustering (primary model) — converged in 5 iterations
• Hierarchical Clustering with Ward linkage (validation model)
• PCA (2 components) used for 2-D cluster visualisation
• Random Forest used as proxy to determine feature importance
• RFM Analysis (Recency, Frequency, Monetary) performed as supplementary segmentation
5. Results & Model Performance
KPI / Metric Target / Benchmark
Silhouette Score (K-Means) 0.516 — well-separated clusters
Silhouette Score (Hierarchical) 0.508 — comparable performance
Optimal Clusters (k) 4 — confirmed by Elbow + Silhouette
Top Feature (importance) Purchase Frequency (most discriminating)
PCA Variance Explained PC1 + PC2 = ~58% of total variance
Customer Segment Profiles
Segment Description
VIP / Champions (26%) High spend, high frequency, recent buyers —
top priority
Regular Shoppers (30%) Moderate spend, consistent frequency —
loyalty focus
Occasional Buyers (24%) High spend per visit, low frequency —
re-engagement neededChurn Risk (19.4%) Low spend, inactive 96+ days — urgent
win-back required
6. Business Recommendations
• VIP Customers: Enrol in Platinum loyalty programme, offer early-access launches and dedicated
support
• Regular Shoppers: Gamified loyalty points (10 pts per Rs.100), weekly deal notifications
• Occasional Buyers: 'We miss you' email at 30-day inactivity, subscription box offers
• Churn Risk: 20% win-back voucher valid 7 days, exit survey, dormant bucket after 60 days
• Refresh segmentation monthly and track cluster migration to monitor retention success
• Build a real-time RFM dashboard for the marketing team
7. Conclusion & Future Work
• K-Means with k=4 produced clear, business-interpretable customer segments
• Purchase Frequency, Total Spend, and Last Purchase Days are the top behavioural drivers
• The Churn Risk segment (19.4%) requires immediate marketing intervention
• Future work: real-time segmentation pipeline, product-level RFM, CLV prediction model
• Recommendation: retrain model quarterly as customer behaviour evolves
