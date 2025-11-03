# Lab Submission Instructions

---

## Student Details

**Name of the team on GitHub Classroom: B1**

**Team Member Contributions:**

**Member 1**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    |152894|
| **Name:**                                                                                          |Ethan Olowo|
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** |I worked on implementing the LSTM model for forecasting, including hyperparameter tuning. I compared the LSTM results with SARIMA and HW forecasts using evaluation metrics like RMSE and bias. I also analyzed the trends and slopes of the forecasts to better understand the behavior they predicted over time. This task helped me understand how to build and train LSTM models for time series forecasting, and interpret the models results. I learned the importance of hyperparameter tuning to improve model performance and how to evaluate models using statistical metrics.|

**Member 2**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    |148445|
| **Name:**                                                                                          |Kipng'etich Gideon|
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** |I worked on implementing the Holt-Winters (HW) forecasting model. I applied the HW method to forecast the next 63 business days and saved the results for further analysis. I also visualized the forecasts to ensure they aligned with the observed trends in the data. I learned how to apply the Holt-Winters method for time series forecasting, including how to model seasonality and trends. This task also helped me understand the importance of visualizing forecasts to interpret the results effectively.|

**Member 3**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    |152613|
| **Name:**                                                                                          |Abdalla Hafsa Fuad|
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** |I worked on the SARIMA model for forecasting and compared its results with the Holt-Winters model. I configured the SARIMA parameters(based on what we had in class and in the previous notebooks), generated forecasts for the next 63 business days, and visualized the results alongside the HW forecasts to analyze their differences.I learned how to configure and apply SARIMA models, including setting seasonal and non-seasonal parameters. Additionally, I gained insights into the strengths and weaknesses of SARIMA compared to Holt-Winters.|

**Member 4**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    |137694|
| **Name:**                                                                                          |Alvin Michael Ogola|
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** |I created the Power BI report and dashboard for the project. I imported the forecasted data into Power BI, designed visualizations such as line charts and tables for the predictions and bar charts and tables for the error metrics, ensuring the results were presented in a clear and interpretable manner. I practiced using Power BI to create effective visualizations and dashboards. This included designing charts that clearly communicate forecast results and creating a dashboard to support decision-making. I also gained a better appreciation for the importance of presenting data in a way that is accessible to non-technical stakeholders, and this helped me revise for the visualization section for the CAT.|

**Member 5**

| **Details**                                                                                        | **Comment** |
|:---------------------------------------------------------------------------------------------------|:------------|
| **Student ID:**                                                                                    |152970|
| **Name:**                                                                                          |Tevin Njaule|
| **What part of the lab did you personally contribute to,** <br>**and what did you learn from it?** |I was responsible for loading the dataset and cleaning it. I ensured the data was properly formatted, handled missing values, and normalized column names. Through this process, I learned the importance of data preprocessing in time series analysis, including handling missing values and ensuring data consistency. I also gained experience in preparing datasets for forecasting models. I then verified the data integrity and saved the cleaned dataset for further analysis. Additionally, I attempted to explore the use of a GPU for training the LSTM model. I followed the steps required to enable GPU acceleration from the previous labs and compared however there were quite a few errors as I was using an AMD GPU instead of an NVIDIA GPU. I tried  DirectML on windows (the dedicated tensorflow plugin) but it did not work, it only detected the GPU. From attempting to implement this I learned more about GPU acceleration and the differences in implementation depending on the GPU manufacturer.|

## Scenario

Your client, a portfolio manager at a financial institution, is seeking to
enhance their investment decision-making using data-driven techniques. They
have provided you with a dataset containing historical daily stock prices
for a publicly traded company. The client wants you to apply time series
forecasting methods to predict the company's stock price for the next 63
business days (the next quarter), supporting their short-term trading and
risk management strategies.

---
## Dataset

Use any OHLCV stock data apart from the ones used in the notebooks.

## Baseline (Required)

1. **Forecast Stock Prices**
   - Use any one forecasting technique (Simple Exponential Smoothing, Double Exponential Smoothing (Holt's Method), Triple Exponential Smoothing (Holt-Winters Method), ARIMA, SARIMA, Prophet, or LSTM) as demonstrated in the notebooks.
   - Forecast the next 63 business days of closing prices.

2. **Save Forecasted Data**
   - Save your forecasted results as a CSV file (`./data/forecast_basic.csv`).

3. **Power BI Import**
   - Import your CSV file into Power BI.
   - Create a simple line chart showing the forecasted closing prices.

---

## Intermediate Level (Recommended)

1. **Compare Multiple Forecasting Methods**
   - Apply at least two different forecasting models (e.g., ARIMA and Prophet, or Holt-Winters and LSTM).
   - Forecast the next 63 business days for each method.

2. **Save Forecasted Data**
   - Save all forecast results in a single CSV file with separate columns for each method (`./data/forecast_intermediate.csv`).

3. **Power BI Dashboard**
   - Import your CSV file into Power BI.
   - Create a dashboard with:
     - A line chart comparing forecasts from each method.
     - A table summarizing forecasted values.

---

## Advanced Level (Optional)

1. **Hyperparameter Tuning & Model Comparison**
   - Apply at least three forecasting models, including LSTM with hyperparameter tuning (as shown in the notebooks).
   - Forecast the next 63 business days for each model and each LSTM configuration.

2. **Save Forecasted Data**
   - Save all forecast results in a single CSV file, with columns for each model and LSTM configuration (e.g., `forecast_advanced.csv`).

3. **Power BI Dashboard**
   - Import your CSV file into Power BI.
   - Create a dashboard with:
     - Comparative line charts for all models and configurations.
     - A summary table of forecasted values.
     - Visuals highlighting differences between models (e.g., error metrics, trends).

4. **Use of NVIDIA GPU**
   - If you have access to an NVIDIA GPU (locally not on Colab), demonstrate what must be done to use it for training the LSTM model to improve performance and reduce training time.
   - Document the impact of using the GPU on training time and model performance in your submission.

---

**General Instructions:**
- Ensure your CSV files include a date column for the forecasted periods.
- Use the code examples in the repository for guidance on saving and formatting your forecast data.
- Your Power BI dashboard should clearly present the forecast results for interpretation and decision-making.

### Video Demonstration

For all the three levels, submit the link to a short video (not more than 4 minutes) demonstrating the forecasting and the created dashboard.

| **Key**                | **Value** |
|:-----------------------|:----------|
| **Link to the video:** |[Google Drive Link](https://drive.google.com/file/d/124tja1jysO1MEYwxgrP3D9Ff2JovMd0H/view?usp=drive_link)|


## Grading Approach

- Baseline = Pass >= 60%
- Intermediate = Merit 75–85%
- Advanced = Distinction >= 86%
