# Creating the Schema
* Because I already created the ERD using MySQL Workbench, I was able to utilize a really helpful **tool called "Forward Engineering"** where the table schema are generated automatically based on the constraints I already detailed manually in my model! Using this option, I got the SQL script generated and ran it.
* I did run into a **problem with the "duplicate foreign key constraint name"**, but I was able to bypass this by just changing the name of the constraint without changing the name of the keys. This was just an administrative modification. Thus I was able to maintain cohesive naming but also differentiate the constraint processes between tables in my code. 
Below, I show an image of how I "Forward Engineered" my ERD into table schemas and here I link the corresponding [Create_Schemas SQL script](https://github.com/tianningchen/stu-db/blob/main/m3_create_schemas.sql).
<br />
<img width="572" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/37c38bd6-52b7-44ad-880b-3a7fd4d8dc9d">
<br />
<img width="303" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/61b4093b-472c-4dc7-987b-d26da37f0b93">
<img width="268" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/03e3dde8-9464-43a2-97d1-ddfba48394ac">

# Importing the Data
_If you'd like to see the entirety of my data importation process, please see this [Import_Data SQL script](https://github.com/tianningchen/stu-db/blob/main/m3_import_data.sql)._
* I began by using another great MySQL Workbench functionality called "Table Data Import Wizard"
<br />
<img width="231" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/78865d5e-b580-4f71-9fff-ec6c2dcb56d6">
<br />
<img width="1014" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/428002ca-ec35-4cde-b605-9b4ac504c9e6">

* Since my data is very clean, I didn't need to update any data in the csv before I imported, nor did I need to do post-import clean up. However, I did attempt to implement some changes that I had planned previously to make my data selection easier (see [Build Database Plan](https://github.com/tianningchen/stu-db/wiki/Build-Database-Plan))
> \-   change all yes/no responses to y/n --> DISCARDED THIS IDEA because it's actually harder to read the difference between 'y'/'n' <br />
> \-   merge the data from students taking math and students taking portuguese into one table before (more details below!) <br />
> \-   decomposing the data (somewhat normalizing it) and sending it into subtables as planned by my schemas

* The first thing I realized was that I forgot to make separate math and Portuguese grades tables in my schema plan. I realized this made redundant the attributes in my courses table for whether or not a student was taking math or Portuguese. I removed the redundancy by creating the two new tables. This part was easy. However, because both tables would need to use a centralized/standardized sid (primary key student ID), I had to learn some new skills to keep my system clean!
* It took me a while to figure out the correct **command to search for duplicates of sections of tuples in other tables**. This was the key to combining the student math and student portuguese tables, because all of the data was the same for each student except the three grades for each class: G1, G2, G3.
<img width="943" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/a088383d-c022-4f91-910c-d484fdb3ae95">

* The next thing that took me a long time was figuring out **how to assign unique IDs ("sid" my primary key!) to all the students**. After assigning IDs to all the students who took portuguese, I only wanted to assign IDs to math students only if they didn't already have one (starting at 650, because there were 649 students in the portuguese class). After some tinkering I figured it out!! Below in the screenshot you can see how the math students who already got assigned an ID have a null value for sid, and everyone has a cleanly incrementing sid value. (I couldn't figure out how to also show the IDs for students in both classes, as SQL's UPDATE function has a strong distaste for self-referencing queries, which made it difficult to subquery for the correct ID from another table.)
<img width="947" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/d1a0ad84-f2fe-4a26-b8de-86981f578378">

* Finally, after clearing these two challenges, I was **able to decompose all of my data** down the way that I wanted to!! I checked to make sure every table had the right number of rows (1005 total unique students; 649 in Portuguese and 395 in math; 39 in both classes) which they did!
<img width="400" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/a4d2d592-3cf7-4a02-8c04-714319eb76a9">
<img width="400" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/5bcd3bc1-8551-45a5-b7f6-553ca271566e">
<img width="400" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/bc11dae2-2b19-4e5c-a7a6-3755b2666a74">
<img width="400" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/bd14969a-cb37-4666-b508-7e86d3629e95">

# Querying the Database
Apologies for the confusion, I decided to change my wiki layout so please [click on this link to see my querying instead!!](https://github.com/tianningchen/stu-db/wiki/Research-Questions)