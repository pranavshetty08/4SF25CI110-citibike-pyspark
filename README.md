# Citi Bike Trip Analysis with PySpark

**PRANAV V SHETTY** | **USN 4SF25CI110**

## Project and dataset

This project uses PySpark to clean and analyze the July 2024 NYC Citi Bike trip records. The goal is to compare ride counts and trip lengths by rider and bike type and find the busiest hours.

The original dataset has **4,722,896 trips** and **13 columns** across five CSV files (**923.32 MB** unzipped). It includes ride IDs, timestamps, stations, coordinates, bike types and rider types.

[Citi Bike data portal](https://citibikenyc.com/system-data) · [July 2024 download](https://s3.amazonaws.com/tripdata/202407-citibike-tripdata.zip)

## Run the notebook

Use Python 3.10+, Java 17 or 21, and at least 5 GB of disk space.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open `Citi_Bike_PySpark.ipynb` and run all cells. The notebook downloads the dataset and writes the Parquet files to `output/citibike_july_2024/`.

## Reading and cleaning

Spark first infers types from a sample, then reads the files again with a fixed schema. The CSV has headers, commas and quoted fields. Station IDs stay as strings to preserve their original format. Timestamps keep the local NYC times, and coordinates use doubles.

`PERMISSIVE` allows the notebook to inspect rows that Spark flags in `_corrupt_record`. Spark flagged **0 corrupt rows**. Separate checks look for missing values, unusual categories, invalid coordinates and nonpositive durations.

| Step | Purpose |
|---|---|
| Trim text and turn blanks into nulls | Treat missing text consistently |
| Lowercase bike and rider labels | Keep category spelling consistent |
| Calculate trip duration in minutes | Compare trip lengths |
| Check IDs, timestamps and duration | Keep trips with valid required fields |
| Map missing or unusual labels to `unknown` | Keep eligible trips in the totals |
| Clear unusable coordinate pairs | Prevent partial or invalid locations |
| Add ride date, start hour and weekend flag | Compare trips by time |
| Rename bike and rider columns | Make the output easier to read |
| Group by rider and bike type | Calculate counts and average durations |
| Rank start hours by ride count | Find peak times for each rider group |

Some trips had missing station details or unusable coordinates. They still count toward ridership. The final data has **2,640** missing start coordinate pairs and **13,602** missing end pairs. `dropDuplicates()` removed **0 rows**, and the check for conflicting ride IDs also found **0**. All required final fields had values. To handle the file size, Spark stored intermediate DataFrames on disk and only collected small summaries into Python.

## Results

| Check | Original | Final |
|---|---:|---:|
| Rows | 4,722,896 | 4,722,896 |
| Columns | 13 | 17 |
| Median trip length (approx.) | 9.66 min | 9.66 min |
| Average trip length | 14.55 min | 14.55 min |

| Rider type | Bike type | Trips | Average duration |
|---|---|---:|---:|
| Member | Electric | 2,338,362 | 12.27 min |
| Member | Classic | 1,293,858 | 11.96 min |
| Casual | Electric | 776,129 | 21.05 min |
| Casual | Classic | 314,547 | 26.10 min |

Members took the most trips, and casual riders had longer trips on average for both bike types. The busiest start hour was **5 p.m.** for members and **6 p.m.** for casual riders.

## Parquet output

Spark wrote **24 Snappy-compressed Parquet files** totaling **251.63 MB**. Reading the files back confirmed **4,722,896 rows** and matching names and types for all **17 columns**. The notebook uses overwrite mode to rebuild the output when rerun. Parquet preserves column types and lets Spark read just the columns a query needs.

![Spark output showing the Parquet files and read-back checks](Parquet_Output.png)
