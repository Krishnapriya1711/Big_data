This project performs large-scale exploratory and analytical processing on Chicago crime data using Apache Spark (PySpark). The analysis focuses on understanding crime patterns across time, location, holidays, and arrest effectiveness using distributed data processing.

The dataset is fetched live from the City of Chicago Open Data API, cleaned, transformed, and analyzed using Spark DataFrames, with visualizations generated using Python libraries.

Key Attributes:

Crime type (primary_type)

Date & time of occurrence

Arrest status

Geographic coordinates (latitude & longitude)

Location descriptions


Tech Stack

Apache Spark (PySpark)

Python

Pandas


1. Data Ingestion & Cleaning

Data fetched via REST API

Converted from Pandas DataFrame to Spark DataFrame

Timestamp parsing and type casting

Geographic filtering to retain valid Chicago coordinates

2. Temporal Crime Analysis

Crime distribution by:

Hour of the day

Day of the week

Week of the year

Identification of peak crime periods

3. Holiday vs Non-Holiday Crime Analysis

Integrated US Holiday Calendar

Added is_holiday flag using Spark UDF

Compared crime counts on holidays vs regular days

4. Arrest Effectiveness Analysis

Converted arrest status to binary format

Computed arrest rates per crime type

Identified crimes with lowest arrest rates

Visualized arrest effectiveness using bar charts

5. Geospatial Filtering & Mapping

Latitude & longitude validation

Filtered to Chicago city bounds

Prepared cleaned data for spatial visualization (Folium)

📊 Sample Visualizations

Weekly crime trends

Arrest rate comparison across crime categories

Bar charts highlighting crimes with low arrest probability

Matplotlib

Folium (for geospatial visualization)

Holidays (US)
