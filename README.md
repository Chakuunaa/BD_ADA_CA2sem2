# Electricity Demand Forecasting Using Deep Learning and Big Data Analytics

## Project Overview

This project was developed as part of my MSc in Data Analytics at CCT College Dublin in 2026.

The project investigates the application of deep learning and distributed computing architectures to electricity demand forecasting using historical European energy data.

The primary focus is on predicting electricity demand in Ireland using Long Short-Term Memory (LSTM) neural networks. The project also explores multi-country electricity demand forecasting using Gated Recurrent Unit (GRU) networks and hybrid CNN-RNN architectures.

Additionally, the project investigates how Hadoop and Apache Spark can support scalable energy data storage, processing and predictive analytics.

## Project Objectives

- Analyse historical electricity demand patterns in Ireland.
- Explore hourly, daily and seasonal electricity consumption trends.
- Develop deep learning models for electricity demand forecasting.
- Compare electricity demand patterns across European countries.
- Evaluate traditional statistical and neural network forecasting approaches.
- Investigate scalable data storage and distributed processing architectures.
- Visualise actual and predicted electricity demand.
- Identify computational limitations and opportunities for future optimisation.

## Dataset

The dataset is derived from the ENTSO-E Transparency Platform and contains historical electricity data across multiple European countries.

| Attribute | Description |
|---|---|
| Dataset | European Electricity Time Series |
| Data Source | ENTSO-E / Open Power System Data |
| File | time_series_60min_singleindex_filtered.csv |
| Time Period | January 2015 – September 2020 |
| Dataset Size | Approximately 50,000 hourly observations |
| Frequency | 60 minutes |
| Timestamp | UTC |
| Primary Target | Actual electricity demand |
| Primary Country | Ireland |

**Data Sources:**

- [ENTSO-E Transparency Platform](https://transparency.entsoe.eu/)
- [Open Power System Data](https://open-power-system-data.org/)

### Selected Countries

| Country | Country Code |
|---|---|
| Ireland | IE |
| Austria | AT |
| Belgium | BE |
| Bulgaria | BG |
| Germany | DE |
| Denmark | DK |
| France | FR |
| Greece | GR |

### Dataset Features

- UTC timestamp
- Actual electricity demand
- Forecast electricity demand
- Wind energy generation
- Year
- Month
- Day
- Hour

The primary LSTM forecasting model uses actual electricity demand as a univariate time series input.

## Project Methodology

### 1. Data Preparation and Preprocessing

The raw electricity dataset was processed and transformed into a suitable format for time series analysis and neural network training.

The preprocessing workflow included:

- Missing value identification and handling
- Timestamp conversion
- UTC time standardisation
- Country-specific data filtering
- Feature extraction
- Data normalisation using MinMaxScaler
- Training and testing data preparation
- Sliding window sequence generation
- Reshaping data for neural network input

### 2. Exploratory Data Analysis (EDA)

Exploratory data analysis was conducted to identify electricity consumption patterns, temporal dependencies and seasonal variations.

The analysis included:

- Historical electricity demand trends
- Hourly electricity consumption patterns
- Daily and monthly demand variations
- Seasonal electricity demand analysis
- Electricity demand distribution
- Multi-country electricity comparisons
- Actual and forecast electricity demand comparisons
- Wind energy generation analysis

Interactive and static visualisations were used to explore relationships between different energy variables.

### 3. Feature Engineering

Time-based features were extracted from the original timestamp column to support exploratory analysis and model development.

These features included:

- Year
- Month
- Day
- Hour
- Day of the week
- Year-month combinations

A sliding window approach was implemented to transform historical electricity demand into sequential inputs for neural network models.

## Forecasting Models

### Long Short-Term Memory (LSTM)

LSTM was selected as the primary forecasting model for Ireland because of its ability to learn temporal dependencies and sequential patterns in time series data.

| Parameter | Configuration |
|---|---|
| Target Country | Ireland |
| Input Variable | Actual electricity demand |
| Sequence Length | 40 time steps |
| Batch Size | 32 |
| Data Scaling | MinMaxScaler |
| Train-Test Split | 80/20 |
| Framework | TensorFlow / Keras |
| Forecasting Approach | Univariate time series |

The model uses the previous 40 hourly observations to predict the next electricity demand value.

Predicted values were inverse-transformed to their original scale and compared against actual electricity demand.

### Gated Recurrent Unit (GRU)

A GRU-based model was developed to extend electricity demand forecasting across eight European countries.

The model architecture included:

- Bidirectional GRU layers
- RepeatVector
- TimeDistributed Dense layer
- Encoder-decoder architecture
- Sequential input processing

GRU was selected to explore an alternative recurrent neural network architecture with lower computational complexity than a comparable LSTM model.

The model supported comparative analysis of electricity demand patterns across multiple countries.

### Hybrid CNN-RNN Model

A hybrid CNN-RNN architecture was explored to combine convolutional feature extraction with recurrent temporal learning.

The CNN component focuses on identifying local patterns and short-term fluctuations, while the recurrent component learns sequential relationships.

### Traditional Forecasting Models

Traditional forecasting approaches were also considered for comparison with deep learning models.

These included:

- ARIMA
- Feedforward Neural Networks

The comparison focused on the ability of different forecasting approaches to capture temporal and nonlinear electricity demand patterns.

## Model Evaluation and Results

Model performance was evaluated through training loss analysis and comparisons between actual and predicted electricity demand.

### LSTM Training Results

| Metric | Reported Result |
|---|---:|
| Initial Training Loss | 0.0113 |
| Final Training Loss | 0.00045 |
| Input Sequence Length | 40 hours |

The reduction in training loss indicates that the model learned patterns within the training dataset.

The predicted electricity demand generally followed historical consumption trends. However, sudden demand changes and irregular peaks remained challenging for the univariate forecasting approach.

Further evaluation using independent test metrics and baseline comparisons would be required to establish forecasting accuracy more conclusively.

## Big Data Architecture

The project investigated a scalable architecture for extending the existing electricity forecasting pipeline to distributed computing environments.

### Proposed Data Processing Pipeline

**ENTSO-E Energy Dataset**

↓

**Data Ingestion – CSV / Local Storage**

↓

**Hadoop Distributed File System (HDFS)**

↓

**Apache Spark – Data Processing and Feature Engineering**

↓

**Sequence Generation and Normalisation**

↓

**Deep Learning – LSTM / GRU / CNN-RNN**

↓

**Electricity Demand Forecasting**

↓

**Data Visualisation and Model Evaluation**

### Hadoop Distributed File System (HDFS)

Hadoop HDFS was investigated as a scalable storage solution for large energy datasets.

The proposed storage architecture supports:

- Distributed data storage
- Country-based data partitioning
- Year-based data partitioning
- Parallel data access
- Fault tolerance
- Horizontal scalability

### Apache Spark

Apache Spark was investigated as a distributed processing framework for extending the existing Python-based preprocessing pipeline.

Potential applications included:

- Large-scale data ingestion
- Distributed data cleaning
- Timestamp processing
- Feature engineering
- Hourly and daily demand aggregation
- Country-based grouping
- Preparation of machine learning datasets

The implemented forecasting experiments were conducted locally using Python and TensorFlow. Hadoop and Spark were evaluated as architectural extensions for future distributed execution.

## Data Visualisation

The project used static and interactive visualisations to communicate electricity demand patterns and forecasting results.

Visualisations included:

- Electricity demand time series
- Actual versus predicted electricity demand
- Multi-country electricity comparisons
- Seasonal electricity consumption patterns
- Training loss curves
- Electricity demand distribution
- Electricity generation and forecast comparisons

These visualisations support the interpretation of complex time series data and model behaviour.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Deep Learning | TensorFlow, Keras |
| Neural Networks | LSTM, GRU, CNN-RNN |
| Time Series Analysis | ARIMA, Statsmodels |
| Data Preprocessing | Scikit-learn |
| Data Visualisation | Matplotlib, Seaborn, Plotly |
| Distributed Storage Architecture | Hadoop HDFS |
| Distributed Processing Architecture | Apache Spark |
| Development Environment | Jupyter Notebook |
| Operating Environment | WSL, Ubuntu, Linux |
| Version Control | Git, GitHub |

## Key Findings

- Electricity demand exhibits daily and seasonal consumption patterns.
- LSTM networks can learn temporal relationships from historical electricity demand.
- GRU networks provide an alternative approach to multi-country time series forecasting.
- Historical electricity demand can be used as an input for short-term forecasting.
- Univariate forecasting models have limitations when predicting sudden demand changes.
- Distributed computing architectures offer opportunities to extend the existing workflow to larger datasets.

## Project Limitations

- Forecasting experiments were conducted in a single-machine environment.
- Distributed storage and processing were investigated but not fully implemented in the forecasting pipeline.
- Model training required significant computational resources.
- The primary LSTM model excluded external variables such as weather and economic indicators.
- Further validation is required to evaluate model generalisation and forecasting accuracy.

## Future Improvements

- Implement distributed data processing using Apache Spark.
- Integrate Hadoop HDFS for scalable energy data storage.
- Explore distributed neural network training.
- Develop multivariate electricity demand forecasting models.
- Incorporate weather and renewable energy generation data.
- Evaluate Transformer-based forecasting architectures.
- Perform additional hyperparameter optimisation.
- Develop interactive electricity forecasting dashboards.

## Skills Demonstrated

- Data Analytics
- Time Series Analysis
- Deep Learning
- Neural Networks
- Predictive Analytics
- Electricity Demand Forecasting
- Feature Engineering
- Data Preprocessing
- Big Data Architecture
- Data Visualisation
- Python Programming
- Model Evaluation
- Linux and WSL

## Academic Context

**Programme:** MSc in Data Analytics

**Institution:** CCT College Dublin, Ireland

**Semester:** Semester 2 – CA1

**Year:** 2026

**Modules:**

- Big Data Storage and Processing
- Advanced Data Analytics

**Original Academic Project Title:**

Application of Distributed Computing and Neural Networks for Energy Data Analysis using Ireland Energy Dataset

## Author

**Chantsalmaa Jamiyangarav**

MSc in Data Analytics | Graphic Design | Data Visualisation

## Disclaimer

This project was developed for academic and research purposes. The forecasting results are based on historical electricity demand data and the selected experimental methodology.
