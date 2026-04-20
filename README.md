# Customer Segmentation Project
ACC102 Track 2 GitHub Data Analysis Project.

**Student:** Isabelle Queen Druant  
**Student ID:** 2582975  
**Module:** ACC102 Mini Assignment  
**Track:** Track 2 – GitHub Data Analysis Project  

## 1. Problem and Intended User
Businesses often serve customers with different characteristics, preferences, and spending patterns. Treating all customers in the same way can reduce the effectiveness of marketing and decision-making. This project uses Python and clustering analysis to identify customer segments from a customer dataset and to show how data can support more targeted business understanding.

The intended user of this project is a business manager, marketing analyst, or beginner data analyst who wants a clear and practical example of customer segmentation using Python.

The objective of this project is to segment customers into meaningful clusters/groups based on available demographic and behavioural indicators so that businesses can apply more suitable marketing decisions and CRM (customer relationship management) strategies to different customer groups, rather than treating all customers in the same way.

## 2. Dataset
This project uses the file:

- `customer_segmentation_data.csv`

The dataset is included in this repository so that the marker can download or clone the project and run it locally.

### Data relevance
Customer segmentation is a common business analytics task because it helps organisations understand differences between customers and supports decisions in areas such as:
- marketing strategy
- customer targeting
- product positioning
- customer relationship management

### Source and access date
- **Source:** [Customer Segmentation Data for Marketing Analysis (Kaggle)](https://www.kaggle.com/datasets/fahmidachowdhury/customer-segmentation-data-for-marketing-analysis)
- **Access date:** 19 April 2026

### Key variables
The dataset contains customer-related variables used to perform segmentation analysis. These variables are used as inputs for exploratory analysis and clustering.

## 3. Project Objective
The objective of this project is to:
- load and inspect customer data using Python
- clean and prepare the dataset for analysis
- explore patterns in the data through summary statistics and visualisation
- apply K-Means clustering to group similar customers
- interpret the resulting segments in a business context

## 4. Methods
The project was completed in Python using a Jupyter Notebook.

### Main analytical workflow
1. Import the required Python libraries  
2. Load the customer dataset  
3. Inspect the dataset structure and data types  
4. Check for missing values or data quality issues  
5. Prepare the relevant variables for clustering  
6. Explore the data using descriptive statistics and visualisations  
7. Apply K-Means clustering  
8. Compare and interpret the resulting customer groups  
9. Present findings through charts and explanations  

### Python libraries used
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

## 5. Key Findings
The analysis shows that customer data can be grouped into distinct segments using clustering methods. The project demonstrates that Python can be used to move from raw customer data to interpretable business insight.

Main findings include:
- customer records can be organised into meaningful groups based on shared characteristics
- clustering helps reveal patterns that are less obvious in the raw dataset
- segmentation can support more focused business decisions rather than using a one-size-fits-all approach
- visual analysis helps explain the differences between customer groups more clearly
- K-Means provides a simple and effective introductory method for customer segmentation analysis

## 6. Business Value
This project creates value by turning raw customer data into a more usable business output. Instead of viewing all customers as one single group, the segmentation approach helps decision-makers think about customer diversity more clearly.

Potential uses include:
- identifying high-value customer groups
- supporting more targeted promotions
- improving communication strategies for different customer types
- helping managers understand customer behaviour in a structured way

## 7. Repository Contents
This repository includes:
- `customer_segmentation_project.ipynb` — the main Jupyter Notebook containing the full analytical workflow
- `customer_segmentation_data.csv` — the dataset used in the analysis
- `requirements.txt` — required Python libraries
- `README.md` — project explanation, findings, and instructions

## 8. How to Run the Project
To run this project locally:

1. Download or clone this repository  
2. Install the required packages using:

```bash
pip install -r requirements.txt
```

3. Open the notebook file:

```text
customer_segmentation_project.ipynb
```

4. Run the notebook cells in order from top to bottom

## 9. Reproducibility Notes
This repository is designed so that the marker can run the project locally. The dataset and required files are included in the repository, and the project uses a relative file structure rather than depending on personal local file paths.

## 10. Demo Video
A short demo video will accompany this project for submission.

The demo video will show:
- the analytical problem
- the intended user
- the dataset used
- the notebook workflow running
- the key outputs and findings
- the structure of the GitHub repository

**Demo video link:** [add your Mediasite link here]

## 11. Limitations and Possible Improvements
This project has several limitations:
- the quality of the results depends on the quality and scope of the dataset
- clustering results can vary depending on the number of clusters selected
- customer behaviour in real life may be more complex than the variables included in this dataset
- interpretation of clusters can be improved with more business context or additional variables

Possible improvements for future development include:
- testing different numbers of clusters
- comparing K-Means with other clustering methods
- including more customer behaviour variables
- adding a dashboard or interactive tool for business users
- providing deeper cluster profiling and business recommendations

## 12. Academic and Professional Note
This repository was created for the ACC102 Mini Assignment. It is intended to demonstrate a clear Python-based analytical workflow, meaningful business interpretation, and a professional GitHub project structure suitable for academic assessment and portfolio development.

## 13. Author
**Isabelle Queen Druant**  
**Student ID:** 2582975
