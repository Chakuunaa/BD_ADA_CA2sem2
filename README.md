# Stock Market Forecasting Using Big Data and Sentiment Analysis

## Project Overview

This project was developed as part of my MSc in Data Analytics at CCT College Dublin in 2026.

The project focuses on developing an end-to-end big data analytics pipeline for stock market forecasting by integrating historical stock prices, social media sentiment analysis, distributed computing and machine learning techniques.

The system combines MongoDB and MySQL for data storage, Apache Spark for data processing, and statistical and deep learning models for short-term stock price forecasting.

Additionally, real-time streaming analytics, database performance benchmarking and an interactive Streamlit dashboard were developed to demonstrate the practical application of modern big data technologies.

## Project Objectives

- Collect, store and process structured and semi-structured financial data.
- Implement database storage solutions using MongoDB and MySQL.
- Apply Apache Spark for big data processing and transformation.
- Perform exploratory data analysis and data wrangling.
- Conduct sentiment analysis on stock-related tweets.
- Develop forecasting features using historical stock prices and sentiment information.
- Implement and compare statistical and deep learning forecasting models.
- Generate 1-day, 3-day and 5-day stock price forecasts.
- Evaluate forecasting performance using RMSE.
- Implement streaming analytics using Apache Spark and a public API.
- Benchmark database performance using YCSB.
- Develop an interactive dashboard to communicate analytical results.

## Dataset

The project combines two primary datasets containing historical financial information and social media content.

| Dataset | Description | Storage |
|---|---|---|
| Stock Price Data | Historical daily stock market information | MySQL |
| Stock Tweet Data | Stock-related tweets and company references | MongoDB |

### Selected Companies

| Company | Stock Symbol |
|---|---|
| Apple | AAPL |
| Amazon | AMZN |
| Google | GOOG |
| Microsoft | MSFT |
| Tesla | TSLA |

### Stock Market Features

- Date
- Open Price
- High Price
- Low Price
- Close Price
- Adjusted Close Price
- Trading Volume

### Social Media Features

- Tweet content
- Company references
- Sentiment scores
- Daily aggregated sentiment

## System Architecture

The project integrates multiple technologies into a complete data analytics pipeline.

```mermaid
flowchart TD
    A[Stock Tweet Dataset] --> C[MongoDB]
    B[Stock Price Dataset] --> D[MySQL]
    C --> E[Apache Spark]
    D --> E
    E --> F[Data Processing]
    F --> G[Sentiment Analysis]
    G --> H[Feature Engineering]
    H --> I[Forecasting Models]
    I --> J[Model Evaluation]
    J --> K[CSV Outputs]
    J --> L[Streamlit Dashboard]
    L --> M[End User]
```

## Project Methodology

### 1. Data Storage and Big Data Infrastructure

#### MongoDB

MongoDB was implemented to store semi-structured social media data.

The document-oriented database architecture provides flexibility for storing tweet content and associated metadata.

The implementation included:

- MongoDB database configuration
- Collection creation
- Tweet data ingestion using Python and PyMongo
- Data storage and retrieval
- Preparation of tweet data for sentiment analysis

#### MySQL

MySQL was implemented to manage structured historical stock price data.

The relational database architecture supports consistent data organisation and efficient querying.

The implementation included:

- MySQL database configuration
- Company-specific table creation
- CSV data ingestion
- SQL queries
- Historical stock price retrieval
- Database storage verification

#### Apache Spark

Apache Spark was used as the primary big data processing framework.

The implementation included:

- Spark Session configuration
- Data loading
- Spark DataFrames
- Resilient Distributed Datasets (RDDs)
- Spark SQL
- Data transformations
- Data aggregation
- Feature engineering
- Streaming analytics

Apache Spark was selected because of its distributed computing capabilities, scalability and support for multiple analytical workloads.

### 2. Exploratory Data Analysis (EDA)

Exploratory data analysis was conducted to understand historical stock market behaviour and identify relevant forecasting patterns.

The analysis included:

- Historical stock price trends
- Closing price comparisons
- Minimum and maximum stock prices
- Trading volume analysis
- Stock price distributions
- Daily price fluctuations
- Volatility analysis
- Cross-company comparisons
- Identification of unusual market behaviour

### 3. Data Cleaning and Preprocessing

The datasets were prepared for statistical modelling and machine learning.

The preprocessing workflow included:

- Date format conversion
- Missing value identification
- Duplicate record removal
- Column name standardisation
- Data type conversion
- Company-specific data filtering
- Dataset integration
- Data normalisation using MinMaxScaler
- Training and testing data preparation

### 4. Sentiment Analysis

Sentiment analysis was performed on stock-related tweets to investigate public opinion and market sentiment.

The sentiment analysis workflow included:

1. Tweet data collection and retrieval.
2. Text preprocessing and cleaning.
3. Sentiment score calculation.
4. Daily sentiment aggregation.
5. Integration of sentiment information with historical stock prices.

The resulting sentiment features provided additional context for financial data analysis beyond historical price movements.

### 5. Feature Engineering

Additional analytical features were generated to capture market trends, historical dependencies and sentiment information.

| Feature | Purpose |
|---|---|
| Daily Returns | Measure daily stock price changes |
| Rolling Averages | Identify underlying market trends |
| Lagged Closing Prices | Capture historical price dependencies |
| Aggregated Sentiment Scores | Represent public market sentiment |

These features created a richer analytical dataset for forecasting and financial market analysis.

## Forecasting Models

Four forecasting models were implemented and investigated.

### ARMA — AutoRegressive Moving Average

ARMA was selected as a traditional statistical forecasting baseline for stationary time series data.

### ARIMA — AutoRegressive Integrated Moving Average

ARIMA was implemented to address non-stationary time series through differencing and historical pattern analysis.

### SARIMA — Seasonal AutoRegressive Integrated Moving Average

SARIMA extends ARIMA by incorporating seasonal components to capture recurring patterns within historical stock prices.

### LSTM — Long Short-Term Memory

LSTM was implemented as the deep learning component of the project.

The neural network architecture was selected because of its ability to learn sequential dependencies and nonlinear relationships within historical financial data.

### Model Comparison

| Model | Model Type | Application |
|---|---|---|
| ARMA | Statistical | Baseline forecasting |
| ARIMA | Statistical | Non-stationary time series forecasting |
| SARIMA | Statistical | Seasonal forecasting |
| LSTM | Deep Learning | Nonlinear sequential forecasting |

## Model Evaluation and Results

Root Mean Squared Error (RMSE) was used as the primary evaluation metric to measure forecasting errors.

Lower RMSE values indicate smaller prediction errors.

### Statistical Model Performance

| Company | ARMA RMSE | ARIMA RMSE | SARIMA RMSE | Best Statistical Model |
|---|---:|---:|---:|---|
| AAPL | 8.842 | 723.317 | 10.906 | ARMA |
| AMZN | 3.906 | 913.568 | 23.011 | ARMA |
| GOOG | 10.446 | 348.255 | 5.190 | SARIMA |
| TSLA | 52.899 | 1260.942 | 32.147 | SARIMA |
| MSFT | 5.774 | 920.601 | 12.031 | ARMA |

The statistical model comparison demonstrated that no single forecasting model performed best across all five companies.

- ARMA achieved the lowest RMSE for Apple, Amazon and Microsoft.
- SARIMA achieved the lowest RMSE for Google and Tesla.
- ARIMA produced substantially higher errors in the reported experiments and requires further investigation.

LSTM was also investigated as a deep learning forecasting approach. However, its RMSE results are not included in the statistical model comparison table.

## Short-Term Stock Price Forecasting

The forecasting pipeline generated stock price predictions for three prediction horizons:

- 1-day forecast
- 3-day forecast
- 5-day forecast

### Example Forecast Results

| Company | 1-Day Forecast | 3-Day Forecast | 5-Day Forecast |
|---|---:|---:|---:|
| AAPL | 132.8405 | 132.8051 | 132.8000 |
| AMZN | 162.9233 | 162.9059 | 162.8985 |
| GOOG | 87.4222 | 87.4631 | 87.4694 |
| MSFT | 222.1203 | 222.1923 | 222.2039 |
| TSLA | 235.1785 | 235.1862 | 235.1866 |

These historical experimental forecasts demonstrate the application of time series modelling across multiple companies and prediction horizons.

## Real-Time Streaming Analytics

A streaming analytics component was implemented using Apache Spark and the Open-Meteo public weather API.

The purpose of this experiment was to demonstrate near-real-time data ingestion and processing capabilities.

### Streaming Workflow

```mermaid
flowchart TD
    A[Open-Meteo API] --> B[Python Data Acquisition]
    B --> C[Spark Streaming]
    C --> D[Data Transformation]
    D --> E[Real-Time Analytical Output]
```

The streaming experiment included:

- Public API integration
- Periodic data acquisition
- Temperature monitoring
- Wind speed monitoring
- Streaming data ingestion
- Near-real-time data transformation
- Analytical output generation

Although weather data was used for demonstration purposes, the same architecture could be adapted to live financial market data, social media feeds and other streaming applications.

**API Source:** [Open-Meteo](https://open-meteo.com/)

## Database Performance Benchmarking

Yahoo Cloud Serving Benchmark (YCSB) was used to investigate the performance characteristics of MongoDB and MySQL.

The benchmarking process focused on:

- Database loading performance
- Insert operations
- Read operations
- Update operations
- Throughput
- Average latency
- Minimum and maximum latency
- 95th and 99th percentile latency

### Benchmark Configuration

| Parameter | Configuration |
|---|---|
| Benchmark Tool | YCSB 0.17.0 |
| Workload | Workload A |
| Record Count | 1,000 |
| Operation Count | 1,000 |
| Database Systems | MongoDB and MySQL |

### Insert Performance

| Database | Insert Operations | Average Insert Latency |
|---|---:|---:|
| MongoDB | 1,000 | 527.06 μs |
| MySQL | 1,000 | 3,346.44 μs |

The recorded insert benchmark showed lower average insertion latency for MongoDB under the tested configuration.

The mixed read and update experiments also demonstrated differences in database performance. These results highlight the importance of selecting database technologies according to data structures, workload requirements and application characteristics.

Benchmark results are specific to the local experimental environment and should not be interpreted as universal database performance rankings.

## Interactive Streamlit Dashboard

An interactive dashboard was developed using Streamlit to present forecasting results and model evaluation metrics.

### Dashboard Features

- Company selection
- 1-day, 3-day and 5-day stock price forecasts
- Cross-company forecast comparisons
- RMSE comparison charts
- Best-performing statistical model identification
- Model performance summaries
- Interactive data tables
- Financial data visualisation

The dashboard provides an accessible interface for exploring analytical results without directly interacting with the underlying Python code.

### Running the Dashboard

Clone the project repository:

```bash
git clone https://github.com/Chakuunaa/BD_ADA_CA2sem2.git
cd BD_ADA_CA2sem2
```

Install Streamlit if required:

```bash
pip install streamlit
```

Run the dashboard application:

```bash
streamlit run dashboard.py
```

Open the dashboard in a web browser:

```text
http://localhost:8501
```

Additional Python dependencies and database configuration may be required to reproduce the complete analytical pipeline.

## Data Visualisation

Static and interactive visualisations were developed throughout the project to communicate analytical findings.

The visualisations included:

- Historical stock price trends
- Stock price comparisons across companies
- Stock market volatility analysis
- Sentiment analysis results
- Actual and predicted stock prices
- Short-term forecast comparisons
- RMSE model comparisons
- Database performance analysis
- Interactive financial dashboards

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python, SQL |
| Big Data Processing | Apache Spark, PySpark |
| NoSQL Database | MongoDB, PyMongo |
| Relational Database | MySQL |
| Data Processing | Pandas, NumPy |
| Statistical Modelling | Statsmodels |
| Deep Learning | TensorFlow, Keras |
| Forecasting Models | ARMA, ARIMA, SARIMA, LSTM |
| Data Preprocessing | Scikit-learn |
| Natural Language Processing | Sentiment Analysis |
| Streaming Analytics | Spark Streaming |
| Database Benchmarking | YCSB |
| API Integration | Open-Meteo API |
| Data Visualisation | Matplotlib, Streamlit |
| Development Environment | Jupyter Notebook, VS Code |
| Operating Environment | Ubuntu, WSL2 |
| Version Control | Git, GitHub |

## Project Structure

The project is organised into two primary analytical notebooks and a dashboard application.

```text
BD_ADA_CA2sem2/
│
├── data/
│   ├── stockprice/
│   ├── stocktweet.csv
│   ├── daily_sentiment.csv
│   ├── tweets_with_sentiment.csv
│   ├── processed_tweet_counts/
│   ├── five_company_forecast_1_3_5_days.csv
│   └── five_company_model_comparison.csv
│
├── notebooks/
│   ├── BigData_Data_Storage_and_Processing.ipynb
│   └── Advanced_Data_Analytics.ipynb
│
├── dashboard.py
└── README.md
```

### Big Data Storage and Processing Notebook

- MongoDB implementation
- MySQL implementation
- Spark Session configuration
- Data loading
- Spark transformations
- Distributed data processing

### Advanced Data Analytics Notebook

- Exploratory data analysis
- Sentiment analysis
- Feature engineering
- Volatility analysis
- ARMA, ARIMA and SARIMA forecasting
- LSTM neural network
- Model evaluation
- Streaming analytics
- YCSB benchmarking
- Data visualisation

## Key Findings

- MongoDB and MySQL provide complementary solutions for semi-structured and structured data storage.
- Apache Spark supports scalable data processing and analytical transformations.
- Social media sentiment provides additional context for understanding market behaviour.
- Forecasting performance varies across companies and model architectures.
- ARMA and SARIMA achieved the lowest statistical forecasting errors for different companies.
- Database benchmarking highlights performance trade-offs between storage technologies.
- Streaming analytics demonstrates the potential for processing continuously arriving data.
- Interactive dashboards improve the accessibility and interpretation of analytical results.

## Project Limitations

- Stock prices are influenced by economic events and external financial factors that were not fully incorporated into the forecasting models.
- Sentiment analysis was based on historical tweet data.
- The forecasting horizon was limited to 1, 3 and 5 days.
- Further evaluation is required to establish whether sentiment features improve forecasting accuracy.
- Additional LSTM evaluation metrics are required for a complete comparison with statistical models.
- Database benchmarking was conducted in a local experimental environment.
- Streaming analytics used weather data rather than live financial market data.

## Future Improvements

- Integrate live stock market APIs.
- Implement real-time financial sentiment analysis.
- Incorporate additional economic and financial indicators.
- Explore advanced deep learning architectures.
- Improve forecasting model evaluation and hyperparameter optimisation.
- Expand database benchmarking across different workloads.
- Develop cloud-based distributed processing infrastructure.
- Deploy the Streamlit dashboard online.
- Extend forecasting to longer prediction horizons.

## Skills Demonstrated

- Data Analytics
- Big Data Analytics
- Data Engineering
- Distributed Computing
- Database Management
- SQL and NoSQL
- Exploratory Data Analysis
- Data Cleaning and Wrangling
- Feature Engineering
- Natural Language Processing
- Sentiment Analysis
- Machine Learning
- Deep Learning
- Time Series Forecasting
- Predictive Analytics
- Model Evaluation
- API Integration
- Streaming Analytics
- Database Performance Benchmarking
- Data Visualisation
- Interactive Dashboard Development
- Python and SQL Programming

## Academic Context

**Programme:** MSc in Data Analytics

**Institution:** CCT College Dublin, Ireland

**Semester:** Semester 2 – CA2

**Year:** 2026

**Modules:**

- Big Data Storage and Processing
- Advanced Data Analytics

**Original Academic Project Title:**

Big Data Analytics for Stock Market Forecasting Using Sentiment Analysis and Machine Learning

## Project Repository

[GitHub Repository](https://github.com/Chakuunaa/BD_ADA_CA2sem2)

## References

1. Apache Software Foundation. [Apache Spark Documentation](https://spark.apache.org/docs/latest/).
2. MongoDB Inc. [MongoDB Documentation](https://www.mongodb.com/docs/).
3. Oracle Corporation. [MySQL Documentation](https://dev.mysql.com/doc/).
4. Box, G. E. P., Jenkins, G. M., Reinsel, G. C. and Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control*. 5th ed. Wiley.
5. Hochreiter, S. and Schmidhuber, J. (1997). Long Short-Term Memory. *Neural Computation*, 9(8), pp. 1735–1780.

## Author

**Chantsalmaa Jamiyangarav**

MSc in Data Analytics | Graphic Design | Data Visualisation

## Disclaimer

This project was developed for academic and research purposes. The forecasting results are based on historical data and experimental models and should not be considered financial or investment advice.
