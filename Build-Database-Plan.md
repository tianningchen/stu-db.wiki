# Organizing The Data
**Preliminary Categories**: to balance the needs for minimal redundancy, efficient querying, and consistent data, I decided to split up the 33 (or 36, if a student is in both math and portuguese classes) attributes of the given datasheet into the following categories:

**Student_Medical (Med)**
* sex - student's sex (binary: 'F' - female or 'M' - male)
* age - student's age (numeric: from 15 to 22)
* health - current health status (numeric: from 1 - very bad to 5 - very good)

**Student_Education (Edu)**
* nursery - attended nursery school (binary: yes or no)
* school - student's school (binary: 'GP' - Gabriel Pereira or 'MS' - Mousinho da Silveira)
* reason - reason to choose this school (nominal: close to 'home', school 'reputation', 'course' preference or 'other')
* higher - wants to take higher education (binary: yes or no)

**Family_Life (Fam)**
* address - student's home address type (binary: 'U' - urban or 'R' - rural)
* famsize - family size (binary: 'LE3' - less or equal to 3 or 'GT3' - greater than 3)
* Pstatus - parent's cohabitation status (binary: 'T' - living together or 'A' - apart)
* guardian - student's guardian (nominal: 'mother', 'father' or 'other')
* famrel - quality of family relationships (numeric: from 1 - very bad to 5 - excellent)

**Parent_Profession (ParProf)**
* Medu - mother's education (numeric: 0 - none, 1 - primary education (4th grade), 2 – 5th to 9th grade, 3 – secondary education or 4 – higher education)
* Fedu - father's education (numeric: 0 - none, 1 - primary education (4th grade), 2 – 5th to 9th grade, 3 – secondary education or 4 – higher education)
* Mjob - mother's job (nominal: 'teacher', 'health' care related, civil 'services' (e.g. administrative or police), 'at_home' or 'other')
* Fjob - father's job (nominal: 'teacher', 'health' care related, civil 'services' (e.g. administrative or police), 'at_home' or 'other')

**Time_Distribution (Time)**
* traveltime - home to school travel time (numeric: 1 - <15 min., 2 - 15 to 30 min., 3 - 30 min. to 1 hour, or 4 - >1 hour)
* studytime - weekly study time (numeric: 1 - <2 hours, 2 - 2 to 5 hours, 3 - 5 to 10 hours, or 4 - >10 hours)
* activities - extra-curricular activities (binary: yes or no)
* romantic - with a romantic relationship (binary: yes or no)
* freetime - free time after school (numeric: from 1 - very low to 5 - very high)
* goout - going out with friends (numeric: from 1 - very low to 5 - very high)

**Course_Records (Courses)**
* absences - number of school absences (numeric: from 0 to 93)
* failures - number of past class failures (numeric: n if 1<=n<3, else 4)
* [deleted] math - (binary: yes or no)
* [deleted] portuguese - (binary: yes or no)

**Academic_Support (Supp)**
* schoolsup - extra educational support (binary: yes or no)
* famsup - family educational support (binary: yes or no)
* paid - extra paid classes within the course subject (Math or Portuguese) (binary: yes or no)
* internet - Internet access at home (binary: yes or no)

**Alcohol_Consumption (Alc)**
* Dalc - workday alcohol consumption (numeric: from 1 - very low to 5 - very high)
* Walc - weekend alcohol consumption (numeric: from 1 - very low to 5 - very high)

**Math_Grades (Math)**
* mG1 - first period grade (numeric: from 0 to 20)
* mG2 - second period grade (numeric: from 0 to 20)
* mG3 - final grade (numeric: from 0 to 20, output target)

**Portuguese_Grades (Port)**
* pG1 - first period grade (numeric: from 0 to 20)
* pG2 - second period grade (numeric: from 0 to 20)
* pG3 - final grade (numeric: from 0 to 20, output target)

_*noting that these questions don't allow for many non-conventional family structures, descriptive non-binary answers, etc._

# Implementing These Categories As Entity/Relationship Sets
Here are a few things I've considered for how I will use these categories and why.
* `Entity identifiers` I need to create primary keys for the students. I would also create ones for the families, in case some students shared families, but there is not an identifier for that in the survey so I could accidentally combine families which have the same attributes but are not actually one and the same. Thus everything will be based on the student id's.
* `Decomposition` I broke down the initial dataset into the above tables primarily for user comfort and efficiency.
* `Normalization` Because all of the data is already collected, I do not need to worry as much about preventing/removing partial or transitive dependencies, so I did not create extensive sub-tables with independent primary keys and such. I will not be changing any of the data, so I am not concerned with normal forms higher than 2NF.
* `Relationship Sets` Similar to my point about normalization, I can think of interesting relationship sets that would certainly augment the dynamic presentation of my data, i.e. it would look cool. However, I believe I could solve the same job of creating clear relationships with a much more user-friendly approach: columns with 'foreign key constraints' (most of the data has a one-to-one `cardinality`, so this is very feasible). By user-friendly, I mean me, of course. I hope to not complicate my own data accessibility for when I'm going to query the data later. 

## Pre-Import Manipulation/Transformation
* I am very lucky; this dataset is already **exceptionally clean** (or has been thoroughly cleaned). I believe this is a result of given response limitations (binary answers like yes/no, no open-ended short answers); it seems like the survey consisted strictly of mandatory multiple-choice prompts. This means I also don't have to worry about _fixing typos, bewaring of null values, or standardizing responses_ like "Mother" and "mother" or "15" and "fifteen" before I import any data. 

## Import Processes
* MySQL Workbench has a handy command called `Table Data Import Wizard` which will allow me to import from a CSV file very easily!

## Post-Import Processes
* Again, because I have a very clean dataset, and I won't be changing or adding any data, I don't need to fix anything post-importation!
However, I do have some ideas about better ways to streamline my data, but am unsure about the implementation right now. For example, I think it might be useful to create a scale of alcohol consumption and assign a category to each student so that I don't always have to reference the entire Alcohol_Consumption entity set. 
* I do need to **organize** the uploaded data into the table format, however. I'm not sure if there's a way to build tables directly based on an ERD plan, but we have practiced importing data and creating tables using CREATE TABLE table_name AS (subquery) which is very efficient. 
* Another import(ant) thing to note, however, is that I do have **two csv files**, as the survey data was collected from students in a math class as well as a Portuguese class. Therefore, there may be some repeat tuples that I need to watch out for. I believe if I add two columns for math/Portuguese class in the Course_Records table, I could keep information about which class the student filled the survey out (while preserving `atomicity`, so there's not a multi-valued "classes" attribute) but eliminate redundant rows. I think I will do this using the DISTINCT command in SQL, but might need to troubleshoot this later.

# Entity-Relationship Diagram
Here is a link to my ERD diagram as a [mwb file](https://github.com/tianningchen/stu-db/blob/main/stu_db_erd.mwb)! (It has been changed since the original upload, as I've updated it to have Math & Portuguese Grades tables which replace two columns in the Courses table
<img width="810" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/99dbb700-3572-455a-bf68-6b5b958832d8">

