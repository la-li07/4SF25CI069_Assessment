# US Road Accident Analysis using PySpark

## 1. Project Overview

This project focuses on analysing US road accident data from 2016 to 2023 using Apache PySpark. The dataset contains millions of accident records with information about accident severity, geographical location, weather conditions, road features and timestamps.

The main objective is to clean, process, transform and analyse large-scale accident data efficiently using PySpark and store the processed dataset in Parquet format.

## 2. Problem Statement

Road accidents are a major transportation and public safety concern. Analysing accident records can help identify accident patterns, frequently affected locations, accident severity and the influence of weather and time on accidents.

This project aims to:

- Process a large-scale dataset using PySpark.
- Identify and handle missing and corrupted values.
- Remove duplicate records.
- Perform data type conversion and feature engineering.
- Analyse accident patterns based on time, location and severity.
- Store the cleaned dataset in an efficient format.

## 3. Dataset Description

The US Accidents dataset contains road accident information collected across the United States between 2016 and 2023.

| Attribute | Description |
|---|---|
| Dataset Name | US Accidents (2016–2023) |
| File Name | US_Accidents_March23.csv |
| File Format | CSV |
| Approximate Size | 3.06 GB |
| Approximate Records | 7.73 million |
| Original Columns | 47 |
| Source | Hugging Face |
| Processing Tool | PySpark |
| Platform | Google Colab |

### Dataset Source

- [Dataset Source](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023)
- [Download Dataset](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023/resolve/main/US_Accidents_March23.csv?download=true)

### Important Dataset Columns

| Column | Description |
|---|---|
| ID | Unique accident identifier |
| Severity | Accident severity level (1–4) |
| Start_Time | Starting time of the accident |
| End_Time | Ending time of the accident |
| City | City where the accident occurred |
| State | State where the accident occurred |
| Start_Lat | Starting latitude |
| Start_Lng | Starting longitude |
| Temperature(F) | Temperature at the accident location |
| Humidity(%) | Humidity percentage |
| Visibility(mi) | Visibility distance |
| Weather_Condition | Weather during the accident |
| Traffic_Signal | Presence of traffic signals |
| Junction | Presence of road junctions |
| Distance(mi) | Distance affected by the accident |

## 4. Technologies Used

- Python
- Apache Spark
- PySpark
- Google Colab
- Google Drive
- CSV
- Parquet

## 5. Project Workflow

1. Dataset acquisition
2. PySpark environment setup
3. Dataset loading and exploration
4. Schema validation
5. Corrupted record detection
6. Data quality checks
7. Data cleaning
8. Null value handling
9. Duplicate removal
10. Feature engineering
11. Accident pattern analysis
12. Final data validation
13. Saving the processed dataset in Parquet format

## 6. Explanation of Steps Performed

### Step 1: Environment Setup

PySpark was installed in Google Colab. Google Drive was mounted to access the large CSV dataset.

A SparkSession was created to perform distributed data processing operations.

### Step 2: Dataset Loading and Exploration

The CSV dataset was loaded using Spark's CSV reader.

The following operations were performed:

- Displayed the original dataset size.
- Counted the total number of records.
- Identified the number of columns.
- Displayed the dataset schema.
- Displayed sample records.

### Step 3: Corrupted Record Detection

The dataset was loaded using `PERMISSIVE` mode to identify malformed CSV records without stopping the entire processing operation.

The `_corrupt_record` column was used to capture corrupted records.

**Result:** No corrupted records were detected during the parsing check.

### Step 4: Schema Validation

A manual schema was defined to assign appropriate data types to the dataset columns.

- Integer type for accident severity.
- Double type for numerical measurements.
- String type for categorical and textual information.

This helped maintain consistent data types and reduced dependency on automatic schema inference.

### Step 5: Data Quality Checks

The following checks were performed:

- Missing values in each column.
- Corrupted records.
- Exact duplicate records.
- Repeated accident IDs.
- Invalid severity values.
- Invalid latitude and longitude values.
- Statistical summaries of numerical columns.
- Timestamp conversion failures.

## 7. Data Cleaning and Null Value Handling

### Null Value Handling

Missing values were identified using PySpark's built-in functions.

Missing categorical values in the following columns were replaced with `Unknown`:

- Weather_Condition
- City
- State

Missing numerical values were retained as null because replacing them with arbitrary values could introduce incorrect information into the analysis.

This approach helped preserve useful records without unnecessarily deleting large amounts of data.

### Duplicate Removal

Exact duplicate records were identified and removed using:

```python
clean = clean.dropDuplicates()
```

The record count before and after duplicate removal was compared to determine the number of duplicate records removed.

## 8. Data Transformations and Feature Engineering

Feature engineering was performed to extract meaningful information from the original dataset.

| Transformation | Purpose |
|---|---|
| Timestamp Conversion | Converts date and time strings into timestamp format |
| Accident_Year | Extracts the year of the accident |
| Accident_Month | Extracts the month of the accident |
| Accident_Hour | Extracts the hour of the accident |
| Is_Weekend | Identifies whether the accident occurred on a weekend |
| Duration_Minutes | Calculates the reported accident duration in minutes |
| Severity_Group | Groups accidents into lower and higher severity |
| State Standardization | Converts state names to uppercase and removes extra spaces |
| Weather Standardization | Removes unnecessary spaces from weather information |
| Column Renaming | Renames Weather_Condition to Weather for readability |

### Severity Group Classification

| Severity | Severity Group |
|---|---|
| 1 | Lower |
| 2 | Lower |
| 3 | Higher |
| 4 | Higher |
| Other or Missing | Unknown |

These transformations make the dataset more suitable for analytical operations and future machine learning applications.

## 9. Accident Pattern Analysis

The processed dataset was grouped and analysed based on:

- Number of accidents by state.
- Number of accidents by hour.
- Accident severity distribution.
- Accident frequency across different weather conditions.
- Accident duration.
- Weekend and weekday accident patterns.

PySpark operations such as `groupBy()`, `count()`, `filter()` and `orderBy()` were used for aggregation and analysis.

## 10. Final Data Validation

After completing the cleaning and transformation process, the final dataset was validated by:

- Displaying the final schema.
- Counting the final records.
- Comparing original and final record counts.
- Checking remaining null values.
- Checking remaining duplicate records.
- Displaying sample transformed records.

## 11. Saving the Dataset in Parquet Format

The processed dataset was saved in Parquet format using:

```python
clean.write.mode("overwrite").parquet(output_path)
```

### Why Parquet?

- Reduces storage requirements through compression.
- Provides faster analytical data processing.
- Preserves data types and schema.
- Supports efficient column-based storage.
- Allows selective reading of required columns.

The saved Parquet dataset was read back into PySpark to verify its schema and record count.

## 12. Challenges Faced and Solutions

| Challenge | Solution |
|---|---|
| Large dataset size | Used PySpark for efficient large-scale processing |
| Slow execution in Google Colab | Focused analysis on important columns and avoided unnecessary repeated operations |
| Missing values | Used appropriate null-handling strategies |
| Corrupted CSV records | Used PERMISSIVE mode and the `_corrupt_record` column |
| Duplicate schema field error | Ensured `_corrupt_record` was added only once |
| Missing Accident_Hour column | Created the column by extracting the hour from Start_Time |
| KeyboardInterrupt during processing | Reduced unnecessary full-dataset scans and expensive operations |
| Large CSV storage requirements | Converted the processed dataset into Parquet format |

## 13. Final Observations

- The dataset contains a large number of accident records covering multiple years.
- Accident severity can be classified into lower and higher severity groups.
- Time-based features make it easier to analyse accident patterns throughout the day.
- Weather and geographical information provide useful variables for accident analysis.
- Missing values require different handling strategies depending on the type and importance of the column.
- PySpark is suitable for processing datasets that are too large for traditional in-memory processing.
- Parquet is more suitable than CSV for repeated analytical operations on large datasets.

## 14. Conclusion

This project demonstrates the use of Apache PySpark for large-scale road accident data processing and analysis.

The dataset was examined, cleaned, validated and transformed through data quality checks, null handling, duplicate removal and feature engineering.

The processed data was stored in Parquet format to improve storage efficiency and future analytical performance.

The project provides a foundation for further research into accident severity prediction, accident-prone locations and road safety analysis using machine learning techniques.

## 15. Project Structure

```text
4SF25CI069_Assessment/
│
├── README.md
├── final_project_US_Accidents.ipynb
├── parquet_output1.png
└── parquet_output2.png
```

## 16. How to Run the Project

1. Download the dataset from the provided source.
2. Upload the CSV file to Google Drive.
3. Open the notebook in Google Colab.
4. Install PySpark.
5. Mount Google Drive.
6. Update the dataset file path.
7. Execute the notebook cells sequentially.
8. Verify the generated Parquet output.


