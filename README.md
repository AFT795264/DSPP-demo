# Data Science Project: Repair Cafe

Growing levels of global consumption and an economic system that encourages people to continually purchase and replace products have intensified concerns regarding the environmental sustainability of consumer products. This project uses repair cafe data to investigate the factors that influence the likelihood of a product being repaired. These indicators can help identify the likelihood that a product can be repaired and inform decisions concerning repair prioritization. The 


## Overview
- **Objective**: This project seeks to address the issue of unsustainable consumption by examining the factors that influence the likelihood of a product being repaired. Understanding these factors is essential for identifying opportunities to encourage repair rather than replacement. This could challenge the mindset that products need replaced and inform repair prioritisation.

- **Dataset**: Data was extracted from the RepairMonitor website which is a online tool that enables repair cafes to easily monitor received products and whether they were repaired or not. Extracted data was in the form of a single Microsoft worksheet. 

- **Methods**: Logistic regression was used to examine the relationships between product factors and the likelihood of repair.
  
- **Results**: Analysis identified that the repairability of products, category, and brand are important predictors for repair success. The model achieved an accuracy of 78% and an ROC-AUC score of 0.82, demonstrating the models success at distinguishing between successful and unsuccessful repairs. These findings provide insight into the characteristics associated with successful product repairs and demonstrate the potential benefits of employing machine learning in issues around sustainability of consumer products. 

## Key Findings
- **Repair Success can be predicted with an accuracy of 78%**: 



- **Strong relationship between repairability and repair success**: Product repairability was investigated as a potential predictor of repair success. Understanding this relationship could provide valuable insights into the importance of o

- **Brand May Influence Repair Outcomes**: Examining repair success rates across brands provides insight into potential differences in repair outcomes. However,  brands with fewer observations may produce misleadingly high or low success rates. Considering both repair percentages and observation counts is important when interpreting results.
- ![Feature Importance](/images/repair_graph_feature_importance.png)
- 
- Include visualisations where appropriate

## Business Impact
- **Business Impact**: Repair cafes could identify products with a high likelihood of successful repair. This could influence initial assessments of products and help businesses make more informed decisions. 
 
## Future Work
- Potential improvements
- - Additional analyses to explore
 
 ## Technical Details
- **Languages**: Python.
- **Libraries**: pandas, scikit-learn, numpy, seaborn, matplotlib.
- **Tools**: Jupyter.
  
## Structure
- `data/`: Contains datasets (with appropriate anonymisation)
- `notebooks/`: Jupyter notebooks with analysis
- `src/`: Python scripts for data processing
- `docs/`: Additional documentation
  
## How to Run
1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Run the main notebook: `jupyter notebook analysis.ipynb`

