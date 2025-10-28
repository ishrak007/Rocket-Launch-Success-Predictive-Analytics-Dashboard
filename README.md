# Rocket Launch Success Predictive Analytics Dashboard

This project explores the factors influencing a spaceship launch success and builds an interactive analytics dashboard to visualize and predict launch outcomes. It demonstrates a complete data science workflow — from data collection and wrangling to visualization and machine learning classification.

---

## Project Overview
This project examines the key technical and operational factors that influence rocket launch success rates. Using data analytics, visualization, and machine learning, it uncovers patterns in launch performance and builds predictive frameworks to estimate the likelihood of successful missions. The work demonstrates a complete analytical lifecycle — from data collection and wrangling to interactive dashboards and classification modeling — delivering actionable insights for performance optimization and decision support.

---

## Objectives
- Analyze launch performance data to identify trends and success factors.  
- Develop an interactive dashboard to visualize launch records and outcomes.  
- Build predictive models to estimate the probability of successful landings.  
- Present insights that can support operational and strategic planning.

---

## Tools & Technologies
- **Languages & Libraries:** Python, Pandas, NumPy, Scikit-learn, BeautifulSoup, Requests  
- **Visualization:** Matplotlib, Seaborn, Plotly, Fo
lium, Plotly Dash  
- **Data Handling:** SQL, API integration, Web Scraping  
- **Machine Learning Models:** Decision Tree, Logistic Regression, K-Nearest Neighbors (KNN), Support Vector Machine (SVM)  
- **Environment:** Jupyter Notebook, Dash app  

---

## Data Sources
- **SpaceX Public API:** Historical launch and rocket data.  
- **Wikipedia Web Scraping:** Supplementary data on Falcon 9 launches and outcomes.  

The combined dataset includes launch sites, payloads, orbits, and mission outcomes from 2010–2020.

---

## Methodology

### 1. Data Collection
- Retrieved launch records via REST API and Wikipedia scraping.  
- Filtered for Falcon 9 missions and cleaned inconsistent or missing data.

### 2. Data Wrangling
- Created categorical labels for launch outcomes.  
- Calculated mission counts by site, orbit, and customer.  
- Merged datasets to form a unified analysis table.

### 3. Exploratory Data Analysis (EDA)
- Used SQL and Python visualization to discover patterns in launch success.  
- Identified growth in success rate from **2013 to 2020**, reaching over **90% success** in recent years.  
- Found that certain orbit types (ES-L1, GEO, HEO, SSO) exhibit higher success rates.

### 4. Interactive Visualizations
- **Folium Map:** Visualized global launch sites and outcomes (green = success, red = failure).  
- **Plotly Dash Dashboard:**  
  - Pie charts showing launch success ratios by site.  
  - Scatter plots correlating payload mass and mission outcome.  
  - Slider controls to explore payload–success relationships interactively.

### 5. Predictive Modeling
- Tested four classification algorithms: Decision Tree, Logistic Regression, SVM, and KNN.  
- Used grid search for hyperparameter tuning.  
- **Decision Tree model** achieved the best performance with **~94% accuracy** on test data.  
- Evaluated results using precision, recall, F1-score, and confusion matrix.

---

## Key Insights
- Rocket launch success has steadily improved since 2013.  
- **KSC LC-39A** emerged as the top-performing launch site with ~41% of total successes.  
- Orbits such as **ES-L1**, **GEO**, and **SSO** have notably higher success rates.  
- Payload and orbit type play key roles in determining landing outcomes.  
- Predictive modeling indicates high reliability in forecasting launch success.

---

## Dashboard Preview
**Dashboard Features:**
- View success rates by site and year.  
- Compare payload weights and landing outcomes.  
- Explore interactive map and scatter plots for spatial and performance insights.  

> *Includes Plotly Dash dashboard and Folium map notebooks.*

---

## 📈 Results Summary
| Model | Test Accuracy | Key Note |
|-------|----------------|----------|
| Decision Tree | 94.4% | Best-performing classifier |
| Logistic Regression | 83% | Baseline model |
| KNN | 88% | Good generalization |
| SVM | 83% | Stable but lower recall |

---
