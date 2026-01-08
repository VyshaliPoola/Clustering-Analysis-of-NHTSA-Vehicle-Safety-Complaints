
# Clustering NHTSA Vehicle Complaints

## By Vyshali Poola

This project applies clustering methods to NHTSA vehicle safety complaints.  
The goal is to group similar complaints based on mileage, model year, make, and
injury information so that patterns in vehicle usage and safety issues can be 
explored.

---

## Project Structure

1. **Data**

    - `data/complaints_data.csv`  
      Original NHTSA ODI complaints file (2020–2024) downloaded from the NHTSA website.

    - `complaints_clean.csv`  
      Cleaned dataset used for clustering from the Created  R Quarto document.

2. **R EDA and Pre-processing**

    - `FinalProject_EDA_Poola.qmd`    

      Quarto document that:

        * loads the raw NHTSA data  
        * performs data cleaning and feature selection  
        * creates exploratory plots  
        * writes the cleaned file `complaints_clean.csv` for use in Python.

3. **Python Clustering Analysis**

    - `Clustering_poola.ipynb`  

      Jupyter Notebook that:

        * imports the cleaned dataset `complaints_clean.csv`  
        * builds a preprocessing pipeline (impute, scale numeric features, and
          one-hot encode categorical features)  
        * runs **K-Means** and **Hierarchical** clustering  
        * chooses the number of clusters using elbow and silhouette plots  
        * analyzes clusters by make and mileage  
        * creates visualizations (cluster sizes, mileage boxplots, PCA plots)
          and saves them into the `figs/` folder.

4. **Presentation**

    - `Presentation_poola.qmd` and `Presentation_poola.html`  

      Reveal.js Quarto presentation summarizing:

        * motivation and research questions  
        * data source and cleaning steps  
        * key EDA findings  
        * clustering methodology  
        * main results and takeaways.
  
5. **Report**

    - `Report_poola.pdf`  

      Report covering Analysis overview and Conclusions.
      
6. **Presentation link**

    - `Presentation_link.docs`  

      It consists of Youtube link in it. 
      
      
      

# Clustering-Analysis-of-NHTSA-Vehicle-Safety-Complaints
