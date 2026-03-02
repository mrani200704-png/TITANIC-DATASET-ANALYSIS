1. Introduction

The Titanic dataset is one of the most popular datasets used for data analysis and machine learning practice. It contains information about the passengers aboard the RMS Titanic, which sank on April 15, 1912.

The purpose of this project is to perform data analysis using Python libraries such as Pandas and NumPy to understand passenger details and analyze survival patterns based on different factors like age, gender, passenger class, and fare.

2. Overview of Dataset

The dataset contains detailed information about passengers, including:

Passenger ID

Survived (0 = No, 1 = Yes)

Passenger Class (Pclass)

Name

Gender (Sex)

Age

Number of Siblings/Spouses (SibSp)

Number of Parents/Children (Parch)

Ticket Number

Fare

Dataset Structure:

The dataset contains multiple rows (passengers) and columns (features).

Some columns like Age and Embarked contain missing values.

Data types include numerical and categorical values.

Cabin

Embarked (Port of Boarding)

3. Methodology

The following steps were followed in this analysis:

Step 1: Importing Libraries

Imported Pandas and NumPy for data manipulation and analysis.

Step 2: Loading the Dataset

Loaded the CSV file using pd.read_csv().

Step 3: Data Exploration

Displayed the first 10 rows using head().

Checked dataset shape using shape.

Viewed dataset information using info().

Generated statistical summary using describe().

Step 4: Handling Missing Values

Filled missing values in Age with the mean.

Filled missing values in Embarked with the mode.

Step 5: Data Manipulation

Created Series for Age, Fare, and Survival.

Used loc and iloc for row selection.

Renamed column "Sex" to "Gender".

Sorted data based on Age and Fare.

Filtered passengers based on conditions.

Step 6: Data Analysis

Created pivot tables.

Grouped data using groupby().

Calculated survival rate.

Merged additional class information with the dataset.


4. Statistics of Analysis

The following statistical insights were obtained:

🔹 Survival Rate

Survival percentage was calculated using:

𝑆
𝑢
𝑟
𝑣
𝑖
𝑣
𝑎
𝑙
 
𝑃
𝑒
𝑟
𝑐
𝑒
𝑛
𝑡
𝑎
𝑔
𝑒
=
Total Survivors
Total Passengers
×
100

5. Conclusion

From this analysis of the Titanic dataset, the following conclusions were drawn:

Gender played a major role in survival — females had a higher survival rate.

Passenger class significantly affected survival chances.

Higher fare-paying passengers were more likely to survive.

Data cleaning (handling missing values) is essential for accurate analysis.

Pandas provides powerful tools for data exploration, manipulation, and statistical analysis.

Overall, this project demonstrates how Python can be effectively used for data analysis and extracting meaningful insights from real-world datasets.
