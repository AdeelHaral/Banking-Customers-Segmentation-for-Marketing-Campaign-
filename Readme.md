# AI-Driven Customer Segmentation for Marketing Strategy

##  Business Problem
Businesses often struggle to identify **high-value customer segments** and tailor marketing campaigns effectively. Traditional segmentation methods can miss subtle patterns in customer behavior, leading to inefficient marketing spend and missed revenue opportunities.

This project leverages **AI-driven customer segmentation** to help the marketing team better understand customers, optimize campaigns, and improve ROI.

---

##  Objective
- Segment customers based on purchasing behavior, demographics, and engagement.
- Identify high-value customer segments for targeted marketing campaigns.
- Provide actionable insights to the marketing team to improve conversion and retention.

---

##  Dataset
- **File:** `Dataset/Marketing_data.csv`
- **Source:** Internal company/synthetic dataset
- **Features:** Customer demographics, purchase history, engagement metrics

---

##  Exploratory Data Analysis (EDA)
Performed thorough EDA to understand customer patterns:

- **Distribution analysis:**  
  ![Distribution Plot](Graphs/Distplot_sns.png)  

- **Correlation heatmap:**  
  ![Correlation Heatmap](Graphs/corr_heatmap.png)  

- **PCA for dimensionality reduction:**  
  ![PCA](Graphs/PCA.png)
- **PCA for dimensionality reduction After Encoder:**  
  ![PCA after Elbow](Graphs/PCA_after_elbow.png)  

**Key Findings:**
- Certain customer groups show high engagement but low conversion.
- Strong correlation between recency/frequency and purchase value.
- Clustering patterns emerged after dimensionality reduction.

---

##  Modeling & Approach
1. **Preprocessing**
   - Handled missing values and categorical encoding
   - Standardized numerical features

2. **Dimensionality Reduction**
   - PCA used for visualization and noise reduction

3. **Clustering Techniques**
   - **K-Means**
     - Optimal clusters determined using the elbow method  
       ![KMeans Elbow](Graphs/kmeans_elbow.png)  
   - **Autoencoder + K-Means**
     - Compared performance against traditional K-Means  
       ![Comparison](Graphs/Comparison_kmean_vs_Autoencode_elbow.png)

4. **Visualization of Segments**
   - Segmented customer groups visualized for clarity  
     ![Customer Segments](Graphs/Segmented_Customer_stories.png)

---

##  Results & Insights
- Identified **distinct customer segments** with actionable characteristics.
- High-value, loyal customer segments identified for targeted campaigns.
- Recommendations included:
  - Personalized marketing for high-value segments
  - Retention campaigns for at-risk segments
  - Resource allocation optimized for maximum ROI

Full **strategic insights report**:  
[`STRATEGIC INSIGHT REPORT_ AI-Driven Market Segmentation.pdf`](Insight_Report_Stakeholders/STRATEGIC INSIGHT REPORT_ AI-Driven Market Segmentation.pdf)

---

##  Tools & Technologies
- Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)
- Machine Learning (K-Means, Autoencoders, PCA)
- Jupyter Notebook (`Python Notebook/Marketing_Department_Case_study.ipynb`)
- PDF reporting for stakeholders

---

##  Business Impact
- **Improved marketing ROI** by targeting specific customer segments.
- **Data-driven marketing strategy** replacing guesswork.
- Supports **personalized campaigns** to increase retention and revenue.

---

##  Next Steps
- Test segments with real-world campaigns and measure conversion lift.
- Integrate segmentation model into live CRM system.
- Explore additional features like website behavior or social media engagement.

---
