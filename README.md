# MA719-7-Project-Submission-Programming-for-Data-Scientists
Flavia Popescu-Richardson MA719-7 Project Submission Programming for Data Scientist

MA719 Individual Project: Do male penguins weigh more than female penguins?

A small data analysis for MA719-7 Programming for Data Scientists at the University of Essex.

The question

Do male penguins weigh more than female penguins, and by how much?

I answer it two ways, across all penguins together and within each species, because the three species are very different sizes and one overall average can hide what is going on. I also check whether island makes a difference, using Adelie penguins only, since they are the one species found on all three islands.

Main finding
Males are heavier. Across 133 penguins with complete weight and sex data, males averaged 4,513 g and females 3,831 g, a gap of 682 g (17.8%). The gap holds within every species, from 15.7% in Chinstrap to 18.3% in Adelie. Among Adelie penguins there is no consistent island effect, as males and females rank the islands in opposite orders.

Files
File	What it is
MA719_7_Project_Submission_Programming_for_Data_Scientists.ipynb	The notebook. Loads and checks the data, answers the question, and draws the chart.
penguins.csv	The data (140 rows).
penguin_functions.py	Two small functions with docstrings, average() and percent_difference().
test_penguin_functions.py	Five pytest tests for those functions, including edge cases (a single value, an empty list, division by zero).
README.md	This file.
The data

penguins.csv is the penguin dataset supplied in the MA719 labs. It is a 140-row version of the Palmer Penguins data collected at Palmer Station, Antarctica (Gorman, Williams and Fraser, 2014; packaged by Horst, Hill and Gorman, 2020).

Columns are species, island, bill length (mm), flipper length (mm), body mass (g), sex and year.
Eight rows have a missing value. The seven missing body mass or sex are left out of the analysis. The one missing only flipper length is kept, because flipper length is not used.

How to run it

Open the notebook in Jupyter or Colab and use Kernel → Restart & Run All.

To run the tests from a notebook cell 
!pytest -q test_penguin_functions.py
