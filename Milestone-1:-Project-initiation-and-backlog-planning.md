<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ProRail Project Advanced Data Science</h1><h2>Milestone 1: Project initiation and backlog planning</h2><p><strong>Authors:</strong><br>J.Q. Steenstra (5064740)<br>R.S. Kleijwegt (6305733)<br>G. Leite Savegnago (5454379)<br>N.J.F. Genevée--Boucheret (6808034)</p><p><strong>Date:</strong> September 2026</p><hr><h1>1. Introduction</h1><p>This document presents the project initiation and corresponding backlog for the ProRail train path analysis project. Each year, ProRail receives requests concerning changes to planned train paths. These requests can arise for different reasons and may vary in scope and characteristics. At the same time, similarities are expected to exist between requests submitted in different timetable years.</p><p>ProRail has therefore initiated this project to use data analysis to identify which types of train path changes recur annually and to determine the nature of these recurring changes. By gaining insight into these patterns, ProRail aims to better anticipate future changes in the annual timetable planning process. This can support more efficient planning and help manage expectations regarding future train path requests.</p><h1>2. Research Questions

## Main research question

What recurring requests and changes can be identified in ProRail's annual train path planning process, how can these changes be characterized, and to what extent can they be predicted for future timetable planning?

## Sub-questions

1. What types of requests and changes can be identified in the available data?

2. Which requests and changes recur across multiple timetable years?

3. Which characteristics and parameters distinguish or characterize these recurring changes?

4. How can recurring changes be categorized based on these characteristics?

5. To what extent can recurring requests or changes be predicted for future timetable planning based on historical patterns and identified characteristics?

## Relation between Research Questions and Methods

The research questions are linked to the planned analysis methods as follows:

| Research Question | Main Analysis Method |
|---|---|
| **RQ1** | Data exploration and feature engineering |
| **RQ2** | Recurrence analysis and similarity matching |
| **RQ3** | Feature analysis |
| **RQ4** | Categorization and possibly clustering |
| **RQ5** | Machine learning and prediction |


# 3. Data Sources

The needed data to answer the research questions and their availability are described below.

| Data | Explanation | Availability |
|---|---|---|
| Identification of a request | Link records to the same request | Available |
| Requested origin and destination | Define the requested train path | Available |
| Identification of a train/service | Match similar services across years | Available |
| Identification of the timetable year | Identify recurrence across years | Available |
| Request type and planning context | Classify the type of request | Available |
| Requested operating days | Identify requested service days | Available |
| Requested route | Define the requested route | Available |
| Final planned route | Detect route changes | Available |
| Requested departure and arrival times | Define requested timing | Available |
| Final departure and arrival times | Measure timing changes | Available |
| Requested train characteristics | Describe requested train properties | Available |
| Final train characteristics | Detect operational changes | Depends on the characteristics |
| Request outcome and status | Determine the final outcome | Available |
| Reason for the change | Explain why changes occurred | It is not quantitative and there are a lot of abbreviations |

*Table 1. Required data for analysing recurring train path requests and changes.*

A number of the columns in the data use abbreviations whose meaning we do not have.

Only two years of data are available. To identify reliable recurring patterns, additional years of data would be beneficial.

# 4. Methods

The project will be based on data cleaning, data analysis, and feature engineering to find characteristics that can be used to classify recurring requests. Furthermore, recurring-pattern analysis methods will be explored.

The ProRail dataset consists of many columns and therefore many potential variables. These variables provide several possibilities for feature engineering.

## 4.1 Feature Engineering Methods

- **Difference features:** Calculate differences between requested and final values, such as departure and arrival time shifts.
- **Binary change indicators:** Indicate whether characteristics such as route, operating days, origin, destination, or train properties have changed.
- **Categorical change features:** Classify changes into categories, for example no change, small change, or large change.
- **Service fingerprinting:** Combine characteristics such as operator, origin, destination, route, departure time, and operating days to identify similar train services across years.
- **Aggregated features:** Combine multiple variables into higher-level indicators, such as whether any operational train characteristic has changed.

## 4.2 Recurring-Pattern Analysis

- **Frequency analysis:** Determine how often specific types of changes occur across different timetable years.
- **Recurrence rate:** Calculate in how many observed years the same change occurs for a comparable train service.
- **Grouping and aggregation:** Group similar train services and compare their changes across years.
- **Similarity matching:** Identify comparable requests or train services between different years based on shared characteristics.
- **Trend analysis:** Investigate whether recurring changes become more or less frequent, or change in magnitude over time.

## 4.3 Machine Learning as a Possible Direction

Considering that the research questions focus mainly on analysing previous events and identifying recurring patterns, machine learning is not the primary focus of the project. However, once the data has been cleaned and meaningful features have been created, machine learning methods could be explored for tasks such as clustering or classification.

## 4.4 Planned Technology Usage

Different applications will be used throughout the project. For each application, several packages or tools will be selected.

| Package / Tool | Version | Role |
|---|---|---|
| **Runtime & environment** |  |  |
| Python | 3.12 | Runtime environment |
| venv | stdlib | Isolated, reproducible environment |
| pip | 24.x | Package installation from `requirements.txt` |
| Git | 2.4x | Version control and collaboration |
| **Data handling & processing** |  |  |
| pandas | 2.3.3 | Data loading, cleaning, request-response comparison, recurrence aggregation |
| NumPy | 2.4.6 | Vectorized numeric operations |
| openpyxl | 3.1.5 | Reading/writing Excel (`.xlsx`) exports |
| missingno | 0.5.2 | Missing/empty-field visualization for data-quality assessment |
| **Categorization & text analysis** |  |  |
| scikit-learn | 1.7.2 | TF-IDF, clustering/classification for categorizing changes |
| SciPy | 1.15.2 | Scientific routines such as distances and statistics |
| statsmodels | 0.14.6 | Statistical testing of change extent and recurrence trends |
| spaCy | 3.8.16 | Dutch NLP: named-entity recognition, lemmatization, keyword extraction |
| `nl_core_news_sm` | 3.8.0 | spaCy Dutch language model |
| NLTK | 3.9.1 | Supplementary tokenization and stopwords |
| RapidFuzz | 3.14.6 | Fuzzy matching for recurring requests across years |
| **Visualization & reporting** |  |  |
| Matplotlib | 3.10.1 | Charts |
| Seaborn | 0.13.2 | Statistical plots |
| Plotly | 6.8.0 | Interactive exploration |
| Jinja2 | 3.1.6 | Exporting result tables to LaTeX/HTML |
| **Notebook environment** |  |  |
| JupyterLab | 4.6.3 | Notebook IDE for exploratory analysis |
| ipykernel | 6.30.1 | Jupyter kernel |

*Table 2. Complete planned technology stack.*

# 5. Team Roles

Every team member has a first and second role. One of these roles is related to data so that the learning goals can be achieved. These roles are interchangeable during the project.

| Name | First Role | Second Role |
|---|---|---|
| G.L. Savegnago | Data Scientist | Documentation Lead |
| R.S. Kleijwegt | Project Coordinator | Data Engineer |
| J.Q. Steenstra | Documentation Lead | Data Scientist |
| N.J.F. Genevée--Boucheret | Data Engineer | Project Coordinator |

*Table 3. Team roles.*