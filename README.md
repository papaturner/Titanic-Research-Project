# Who Survives the Titanic?

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

A machine learning project that predicts which Titanic passengers survived, using data on 891 people.

![Project summary](docs/summary.png)

### [Open the full notebook](work/titanic_research_project.ipynb)

## Results

I tuned four classifiers with 5 fold cross validation and compared them to a baseline that always guesses "died".

| Model | Test accuracy |
|---|---|
| **Decision Tree** | **82.7%** |
| KNN | 82.1% |
| SVC | 80.4% |
| Gaussian NB | 80.4% |
| Baseline | 58.7% |

![Model comparison](docs/models.png)

## What I found

* Women in 1st class survived at 97% while men in 3rd class survived at 14%
* Families of 2 to 4 did better than solo travelers and big families
* Pulling the title out of each name (Mr, Mrs, Master) turned out to be a really useful feature
* The winning tree only needed 3 levels, so survival came down to a few big factors

![The winning decision tree](docs/tree.png)

**Where it falls short:** the model still misses about a quarter of the people who actually survived.

## Run it

```bash
git clone https://github.com/papaturner/Titanic-Research-Project.git
cd Titanic-Research-Project
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook work/titanic_research_project.ipynb
```

## Author

**Maxwell Turner**, Computer Science (AI) student at Full Sail University

[LinkedIn](https://www.linkedin.com/in/maxwell-turner-081373342) | [More projects](https://github.com/papaturner)
