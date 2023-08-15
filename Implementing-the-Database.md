# Creating the Schema
* Because I already created the ERD using MySQL Workbench, I was able to utilize a really helpful tool called "Forward Engineering" where the table schema are generated automatically based on the constraints I already detailed manually in my model! Using this option, I got the SQL script generated and ran it.
* I did run into a problem with the "duplicate foreign key constraint name", but I was able to bypass this by just changing the name of the constraint without changing the name of the keys. This was just an administrative modification. Thus I was able to maintain cohesive naming but also differentiate the constraint processes between tables in my code. 
Below, I show an image of how I "Forward Engineered" my ERD into table schemas and [here I link the corresponding SQL script]().
<img width="572" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/37c38bd6-52b7-44ad-880b-3a7fd4d8dc9d">
<br />
<img width="303" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/61b4093b-472c-4dc7-987b-d26da37f0b93">
<img width="268" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/03e3dde8-9464-43a2-97d1-ddfba48394ac">

