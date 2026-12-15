# SpaceX Falcon 9 Landing Prediction - Data Science Capstone

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)

An end-to-end data science project that predicts whether the first stage of a SpaceX Falcon 9 rocket will land successfully. Because a reusable first stage cuts launch costs sharply, predicting the landing outcome helps estimate the cost of a launch.

Completed as the capstone for the IBM Data Science Professional Certificate.

---

## Project Workflow

| Step | Notebook | What it does |
|------|----------|--------------|
| 1. Data collection (API) | `jupyter-labs-spacex-data-collection-api-v2.ipynb` | Collects launch data from the SpaceX REST API |
| 2. Data collection (web scraping) | `jupyter-labs-webscraping.ipynb` | Scrapes Falcon 9 launch records from Wikipedia with BeautifulSoup |
| 3. Exploratory analysis | `jupyter-labs-eda-dataviz-v2.ipynb` | Explores the data with pandas, Matplotlib and Seaborn, and engineers features |
| 4. Launch site analysis | `lab-jupyter-launch-site-location-v2.ipynb` | Maps launch sites and outcomes with Folium |
| 5. Mapping practice | `DV0101EN-Exercise-Generating-Maps-in-Python.ipynb` | Builds interactive maps in Python |
| 6. Machine learning | `SpaceX-Machine-Learning-Prediction-Part-5-v1.ipynb` | Trains and tunes Logistic Regression, SVM, Decision Tree and KNN classifiers |

## Skills Demonstrated

- Data collection from REST APIs and web scraping
- Data cleaning and feature engineering
- Exploratory data analysis and visualisation
- Interactive geospatial maps
- Classification models with hyperparameter tuning (GridSearchCV)

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Folium, scikit-learn, BeautifulSoup, Jupyter Notebook

## How to Run

1. Clone the repository: `git clone https://github.com/TERRA237/Data-science-capstone-project.git`
2. Install the libraries: `pip install pandas numpy matplotlib seaborn folium scikit-learn beautifulsoup4 requests`
3. Open the notebooks in Jupyter and run them in the order shown above.

## Author

**Mbur Terence L.** - [@TERRA237](https://github.com/TERRA237)
