# 🛒 E-Commerce Customer Churn Analysis

A data-driven project analyzing customer churn patterns in the e-commerce domain using historical transactional data.  
The goal is to uncover key drivers of churn and provide actionable retention strategies to strengthen customer relationships and ensure long-term business viability.

---

## 📌 Objectives
- Identify churn drivers across payment modes, tenure, satisfaction, complaints, and demographics.
- Build a structured churn analysis pipeline with SQL queries and BI dashboards.
- Provide actionable recommendations for targeted retention strategies.
- Enable lifecycle-based engagement and region-specific interventions.

---

## 🛠 Scope & Methodology
### Data Cleaning
- Imputed missing values (mean for numeric, mode for categorical).
- Removed outliers (e.g., unrealistic delivery distances).
- Validated dataset integrity.

### Data Transformation
- Standardized categorical values (e.g., *COD → Cash on Delivery*).
- Renamed columns for clarity.
- Created derived fields: `ComplaintReceived`, `ChurnStatus`.
- Dropped redundant columns.

### Exploratory Analysis
- SQL queries for churn rate by:
  - Payment mode
  - Tenure
  - Satisfaction score
  - Complaints
  - City tier
  - High-risk segments (payment mode + order category + gender)

### Dashboard Integration
- Modular SQL views (`vw_churn_summary`, `vw_churn_by_payment`, etc.).
- Plug-and-play integration with Power BI/Tableau.

---

## 📊 Key Insights
- **Payment Mode**: COD customers churn more → trust/delivery issues.  
- **Tenure**: New customers churn quickly if onboarding is weak.  
- **Satisfaction**: Low scores strongly predict churn.  
- **Complaints**: Complaint-driven churn signals poor resolution processes.  
- **City Tier**: Tier 2/3 cities show higher churn → logistics/service gaps.  
- **High-Risk Segments**: Male COD users in fashion categories most vulnerable.  

---

## ✅ Recommendations
- Lifecycle-based engagement (onboarding vs. loyalty programs).
- Promote digital payments with incentives.
- Strengthen complaint resolution processes.
- Invest in Tier 2/3 logistics and localized marketing.
- Segment-specific retention campaigns (e.g., fashion + COD customers).

---

## 📈 Deliverables
- **Cleaned Dataset**: Imputed, standardized, validated.  
- **SQL Scripts**: For cleaning, transformation, and churn analysis.  
- **Dashboard Views**: Ready for BI integration.  
- **Executive Insights**: Actionable recommendations for retention.  

---

## 🔮 Future Work
- Predictive modeling (logistic regression, decision trees, random forests).
- Advanced segmentation (clustering for hidden customer groups).
- RFM analysis for loyalty and spending behavior.
- Dashboard enhancements with predictive churn scores.
- A/B testing of retention strategies.
- Expansion to Indian e-commerce context (UPI adoption, COD trust factors).

---

## 📚 Conclusion
The project demonstrates how structured **data cleaning, transformation, and exploratory analysis** can uncover meaningful churn drivers.  
By linking churn to payment trust, satisfaction, complaints, and regional factors, the analysis provides a foundation for **targeted retention strategies** that reduce attrition and strengthen customer loyalty.

---

## 📂 Project Structure
customer_churn.sql        # SQL scripts for cleaning & analysis
churn_dashboard.pbix       # Power BI dashboard
README.md                  # Documentation

