# NumPy, Pandas, Matplotlib & Seaborn

## Complete Beginner-Friendly Explanation with Real-Life Analogies and Examples

These four Python libraries are widely used in **Data Science, Data
Analytics, Artificial Intelligence, and Machine Learning**.

Imagine you are working in a college and you have collected information
about 500 students, including:

-   Student names
-   Roll numbers
-   Marks
-   Attendance
-   Study hours
-   Department
-   Performance

Now, you want to analyse the students' performance, calculate average
marks, identify toppers, and create graphs.

Doing everything manually would take a lot of time. This is where these
four Python libraries help.

## The four libraries at a glance

### 1. NumPy -- Numerical Calculations

Helps perform mathematical calculations quickly and efficiently.

**Real-life analogy:** Think of it as a super-fast calculator.

### 2. Pandas -- Data Management

Helps store, organize, clean, and analyse data in tables.

**Real-life analogy:** Think of it as Excel inside Python.

### 3. Matplotlib -- Data Visualization

Helps create graphs, charts, and plots from data.

**Real-life analogy:** Think of it as a tool for drawing graphs.

### 4. Seaborn -- Advanced Data Visualization

Helps create attractive and informative statistical graphs.

**Real-life analogy:** Think of it as an advanced, stylish graph
designer.

------------------------------------------------------------------------

# 1. NumPy (Numerical Python)

## What is NumPy?

NumPy stands for **Numerical Python**.

It is a Python library used to perform mathematical and numerical
operations on large amounts of data.

It allows us to work with arrays and perform calculations quickly
without writing lengthy loops.

## Real-life analogy

Imagine you are a mathematics teacher.

You have 100 students, and you want to calculate the marks of every
student after adding 5 bonus marks.

If you calculate each student's marks individually, it takes time.

Instead, imagine having a calculator that adds 5 marks to all 100
students simultaneously.

That is similar to what NumPy does.

## Important concepts in NumPy

  -----------------------------------------------------------------------
  Concept                             Simple meaning
  ----------------------------------- -----------------------------------
  Array                               Collection of values

  Dimensions                          Number of directions in an array

  Shape                               Number of rows and columns

  Indexing                            Accessing a particular value

  Slicing                             Selecting a portion of an array

  Mathematical operations             Addition, subtraction,
                                      multiplication, etc.
  -----------------------------------------------------------------------

## Example 1: Creating an array

``` python
import numpy as np

marks = np.array([80, 75, 90, 85, 70])

print(marks)
```

Output:

``` text
[80 75 90 85 70]
```

**Explanation:**

-   `import numpy as np` -- Imports the NumPy library.
-   `np.array()` -- Creates a NumPy array.
-   `marks` -- Stores the marks of five students.

## Example 2: Mathematical operations

``` python
import numpy as np

marks = np.array([80, 75, 90, 85, 70])

print(marks + 5)
print(marks - 5)
print(marks * 2)
print(marks / 2)
```

Output:

``` text
[85 80 95 90 75]
[75 70 85 80 65]
[160 150 180 170 140]
[40.  37.5 45.  42.5 35.]
```

Notice something important: NumPy performs operations on every element
automatically.

## Example 3: Finding statistical values

``` python
import numpy as np

marks = np.array([80, 75, 90, 85, 70])

print("Total:", np.sum(marks))
print("Average:", np.mean(marks))
print("Highest:", np.max(marks))
print("Lowest:", np.min(marks))
```

Output:

``` text
Total: 400
Average: 80.0
Highest: 90
Lowest: 70
```

## Where is NumPy used in real life?

-   Calculating student marks and averages.
-   Scientific calculations.
-   Image processing.
-   Machine Learning algorithms.
-   Financial calculations.
-   Processing large numerical datasets.

**Remember:** NumPy = Fast mathematical calculations using arrays.

------------------------------------------------------------------------

# 2. Pandas (Data Analysis Library)

## What is Pandas?

Pandas is a Python library used to **organize, manipulate, clean, and
analyse structured data**.

It allows us to work with data in rows and columns, just like Microsoft
Excel.

For example, imagine you have an Excel sheet containing 500 students'
information. You want to find students who scored more than 80 marks.

Pandas can perform this task using just a few lines of Python code.

## Real-life analogy

Think about a school office.

The office maintains records of students:

-   Student ID
-   Name
-   Age
-   Department
-   Marks

The office staff use registers or Excel sheets to maintain these
records.

Pandas works similarly, but it allows Python to manage and analyse those
records automatically.

## Important concepts in Pandas

  Concept                   Simple meaning
  ------------------------- -------------------------------------
  Series                    One-dimensional labelled data
  DataFrame                 Table containing rows and columns
  Reading data              Importing Excel or CSV files
  Filtering                 Selecting specific records
  Sorting                   Arranging data
  Handling missing values   Finding and managing empty data
  GroupBy                   Grouping similar records
  Data analysis             Understanding information from data

## Example 1: Creating a DataFrame

``` python
import pandas as pd

data = {
    "Name": ["Arun", "Rahul", "Priya", "Sneha"],
    "Marks": [85, 70, 95, 80],
    "Age": [20, 21, 19, 20]
}

df = pd.DataFrame(data)

print(df)
```

Output:

      Name      Marks   Age
  --- ------- ------- -----
    0 Arun         85    20
    1 Rahul        70    21
    2 Priya        95    19
    3 Sneha        80    20

**Explanation:**

-   `import pandas as pd` -- Imports Pandas.
-   `data` -- Stores student information.
-   `pd.DataFrame()` -- Converts the information into a table.
-   `df` -- Stores the DataFrame.

## Example 2: Accessing a column

``` python
print(df["Name"])
```

Output:

``` text
0     Arun
1    Rahul
2    Priya
3    Sneha
```

This displays only the Name column.

## Example 3: Filtering students

Suppose you want to find students who scored more than 80 marks.

``` python
top_students = df[df["Marks"] > 80]

print(top_students)
```

Output:

      Name      Marks   Age
  --- ------- ------- -----
    0 Arun         85    20
    2 Priya        95    19

Pandas automatically filters the records based on the condition.

## Example 4: Finding average marks

``` python
print("Average Marks:", df["Marks"].mean())
```

Output:

``` text
Average Marks: 82.5
```

## Example 5: Sorting students by marks

``` python
result = df.sort_values("Marks", ascending=False)

print(result)
```

This displays students from highest marks to lowest marks.

## Where is Pandas used in real life?

-   Analysing student performance.
-   Managing employee records.
-   Analysing sales reports.
-   Reading Excel and CSV files.
-   Cleaning incomplete datasets.
-   Analysing customer information.
-   Analysing financial transactions.

**Remember:** Pandas = Organizing, cleaning, and analysing data in
tables.

------------------------------------------------------------------------

# 3. Matplotlib (Data Visualization)

## What is Matplotlib?

Matplotlib is a Python library used to represent data visually through
graphs and charts.

Sometimes, looking at hundreds or thousands of numbers makes it
difficult to understand the information.

Graphs help us understand the data quickly.

## Real-life analogy

Imagine a college principal wants to understand the performance of
students in five subjects.

You give the principal a list of 500 students' marks.

Reading all the numbers is difficult.

Instead, you create a bar chart showing the average marks in each
subject.

Now, the principal can easily identify which subject has the highest and
lowest performance.

That is what Matplotlib does.

## Important types of charts

### 1. Bar Chart

Used to compare different categories.

**Example:** Comparing marks in different subjects.

### 2. Line Chart

Used to show changes over time.

**Example:** Monthly sales of a company.

### 3. Pie Chart

Used to represent proportions or percentages.

**Example:** Percentage of students in different departments.

### 4. Scatter Plot

Used to identify relationships between two numerical variables.

**Example:** Relationship between study hours and marks.

## Example 1: Creating a bar chart

``` python
import matplotlib.pyplot as plt

subjects = ["Python", "Java", "C", "SQL"]
marks = [85, 75, 90, 80]

plt.bar(subjects, marks)

plt.title("Student Performance")
plt.xlabel("Subjects")
plt.ylabel("Marks")

plt.show()
```

**Explanation:**

-   `import matplotlib.pyplot as plt` -- Imports the plotting module.
-   `subjects` -- Stores subject names.
-   `marks` -- Stores marks.
-   `plt.bar()` -- Creates a bar chart.
-   `plt.title()` -- Adds a chart title.
-   `plt.xlabel()` -- Adds the X-axis label.
-   `plt.ylabel()` -- Adds the Y-axis label.
-   `plt.show()` -- Displays the graph.

## Example 2: Creating a line chart

``` python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr", "May"]
sales = [10000, 15000, 12000, 20000, 25000]

plt.plot(months, sales, marker="o")

plt.title("Monthly Sales")
plt.xlabel("Months")
plt.ylabel("Sales")

plt.show()
```

This graph helps us understand how sales increase or decrease every
month.

## Where is Matplotlib used in real life?

-   Business sales reports.
-   Student performance analysis.
-   Stock market data visualization.
-   Weather forecasting data.
-   Scientific research.
-   Financial reports.

**Remember:** Matplotlib = Converting numerical data into graphs.

------------------------------------------------------------------------

# 4. Seaborn (Statistical Data Visualization)

## What is Seaborn?

Seaborn is a Python library used to create attractive and informative
statistical graphs.

It is built on top of Matplotlib.

Seaborn makes it easier to create advanced visualizations with less
code.

It is especially useful for understanding patterns, relationships,
distributions, and correlations in data.

## Real-life analogy

Imagine you are a data analyst working for an e-commerce company.

The company wants to understand:

-   Which products sell the most?
-   Does product price affect sales?
-   Which month has the highest sales?
-   Are customers spending more or less?
-   Is there a relationship between advertising and sales?

A normal table may not clearly show all these patterns.

Seaborn helps create visual graphs that make these relationships easier
to understand.

Think of it this way:

-   Matplotlib is like drawing a graph manually.
-   Seaborn is like using a ready-made professional graph design tool.

## Important concepts in Seaborn

  Concept        Simple meaning
  -------------- ----------------------------------------------------------
  Bar Plot       Compare values across categories
  Count Plot     Count how many times categories appear
  Scatter Plot   Understand relationships between variables
  Heatmap        Show numerical relationships using colours
  Box Plot       Understand data distribution and outliers
  Histogram      Understand how values are distributed
  Pair Plot      Compare relationships between multiple numerical columns

## Example 1: Creating a count plot

``` python
import seaborn as sns
import matplotlib.pyplot as plt

data = {
    "Department": ["CS", "IT", "CS", "BCA", "IT", "CS"]
}

sns.countplot(x="Department", data=data)

plt.title("Students in Each Department")
plt.show()
```

**Explanation:**

-   `import seaborn as sns` -- Imports Seaborn.
-   `sns.countplot()` -- Counts the number of occurrences in each
    category.
-   `x="Department"` -- Selects the Department column.
-   `data=data` -- Provides the dataset.
-   `plt.show()` -- Displays the graph.

This helps identify which department has the highest number of students.

## Example 2: Creating a scatter plot

``` python
import seaborn as sns
import matplotlib.pyplot as plt

data = {
    "Study_Hours": [1, 2, 3, 4, 5, 6],
    "Marks": [40, 50, 55, 65, 80, 90]
}

sns.scatterplot(
    x="Study_Hours",
    y="Marks",
    data=data
)

plt.title("Study Hours vs Marks")
plt.show()
```

**What can we understand?**

The graph helps us observe whether students who study for more hours
tend to score higher marks.

This is an example of understanding the relationship between two
variables. It does not by itself prove that studying more causes higher
marks.

## Example 3: Creating a heatmap

``` python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd

data = pd.DataFrame({
    "Maths": [80, 90, 70, 85],
    "Science": [75, 95, 65, 80],
    "English": [85, 80, 75, 90]
})

correlation = data.corr()

sns.heatmap(correlation, annot=True)

plt.title("Subject Correlation")
plt.show()
```

**Explanation:**

-   `data.corr()` -- Calculates the correlation between numerical
    columns.
-   `sns.heatmap()` -- Creates a colour-based visualization.
-   `annot=True` -- Displays the correlation values inside the heatmap.

A correlation value close to +1 indicates a strong positive
relationship, while a value close to -1 indicates a strong negative
relationship.

## Where is Seaborn used in real life?

-   Understanding customer behaviour.
-   Analysing sales patterns.
-   Finding relationships between variables.
-   Identifying unusual data values.
-   Analysing student performance.
-   Statistical research.
-   Exploratory Data Analysis (EDA).

**Remember:** Seaborn = Creating advanced statistical graphs to
understand patterns in data.

------------------------------------------------------------------------

# 5. Difference between all four libraries

This is one of the most important things to understand.

  -----------------------------------------------------------------------
  Library                 Main purpose            Real-life analogy
  ----------------------- ----------------------- -----------------------
  NumPy                   Numerical calculations  Calculator

  Pandas                  Data management and     Excel
                          analysis                

  Matplotlib              Creating graphs         Graph drawing tool

  Seaborn                 Advanced statistical    Professional graph
                          visualization           designer
  -----------------------------------------------------------------------

## Understand using one real-life example

Imagine you are analysing the performance of 100 college students.

### Step 1: NumPy

Calculate total marks, average marks, maximum marks, and minimum marks.

**Purpose:** Numerical calculations.

### Step 2: Pandas

Organize student names, marks, attendance, and departments into a table.
Filter toppers and analyse results.

**Purpose:** Data management and analysis.

### Step 3: Matplotlib

Create bar charts and line charts to display student performance.

**Purpose:** Data visualization.

### Step 4: Seaborn

Create heatmaps and statistical graphs to identify relationships between
attendance, study hours, and marks.

**Purpose:** Advanced data visualization.

### Final Result

A complete student performance analysis report with calculations,
organized data, and visual graphs.

------------------------------------------------------------------------

# 6. One practical example using all four libraries

Let's combine everything into one small project.

**Project: Student Marks Analysis**

We will:

1.  Create student data.
2.  Calculate average marks using NumPy.
3.  Organize and filter data using Pandas.
4.  Create a bar chart using Matplotlib.
5.  Create a heatmap using Seaborn.

``` python
# Import libraries

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns


# Student information

data = {
    "Name": ["Arun", "Rahul", "Priya", "Sneha", "Kiran"],
    "Maths": [85, 70, 95, 80, 75],
    "Science": [90, 75, 88, 85, 80],
    "English": [80, 85, 90, 75, 70]
}


# Pandas: Create a DataFrame

df = pd.DataFrame(data)

print(df)


# NumPy: Calculate average marks

df["Average"] = np.mean(
    df[["Maths", "Science", "English"]].values,
    axis=1
)

print("\nStudent Average:")
print(df[["Name", "Average"]])


# Pandas: Find students scoring above 80 average

top_students = df[df["Average"] > 80]

print("\nTop Students:")
print(top_students)


# Matplotlib: Create a bar chart

plt.bar(df["Name"], df["Average"])

plt.title("Student Average Marks")
plt.xlabel("Students")
plt.ylabel("Average Marks")

plt.show()


# Seaborn: Create a heatmap

sns.heatmap(
    df[["Maths", "Science", "English"]].corr(),
    annot=True
)

plt.title("Subject Correlation")

plt.show()
```

This small project demonstrates how all four libraries can work together
in a real Data Science task.

------------------------------------------------------------------------

# 7. Which library should you learn first?

If you are starting Data Science from zero, follow this learning order:

1.  **NumPy**
    -   Arrays
    -   Dimensions
    -   Indexing
    -   Slicing
    -   Mathematical operations
    -   Statistical functions
2.  **Pandas**
    -   Series
    -   DataFrames
    -   Reading CSV/Excel files
    -   Filtering
    -   Sorting
    -   Data cleaning
    -   Grouping
3.  **Matplotlib**
    -   Bar charts
    -   Line charts
    -   Pie charts
    -   Scatter plots
    -   Titles and labels
    -   Chart customization
4.  **Seaborn**
    -   Count plots
    -   Box plots
    -   Histograms
    -   Scatter plots
    -   Heatmaps
    -   Pair plots

------------------------------------------------------------------------

# 8. Practice questions for students

After learning these four libraries, try these practical exercises.

  ------------------------------------------------------------------------
                           No. Practical task        Library
  ---------------------------- --------------------- ---------------------
                             1 Calculate the average NumPy
                               of 20 students' marks 

                             2 Find the highest and  NumPy
                               lowest marks          

                             3 Create a student      Pandas
                               information table     

                             4 Filter students       Pandas
                               scoring above 75      

                             5 Sort students         Pandas
                               according to marks    

                             6 Create a subject-wise Matplotlib
                               bar chart             

                             7 Create a monthly      Matplotlib
                               sales line chart      

                             8 Analyse               Seaborn
                               department-wise       
                               student counts        

                             9 Create a heatmap for  Seaborn
                               subject correlations  

                            10 Analyse the           Pandas + Seaborn
                               relationship between  
                               attendance and marks  
  ------------------------------------------------------------------------

------------------------------------------------------------------------

# Final Takeaway

Remember these four sentences:

-   **NumPy:** I calculate numbers.
-   **Pandas:** I organize and analyse data.
-   **Matplotlib:** I visualize data using graphs.
-   **Seaborn:** I visualize statistical patterns beautifully.

## Recommendation

Don't just memorize the definitions. Practise all four libraries using
one common dataset, such as student marks, employee salaries, or company
sales. This will help you understand how these libraries are actually
used in Data Science.
