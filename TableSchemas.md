<!-- SaiKumar Immadi -->
## Designing Table Schema  
#### we are going to design schema for the data provided in the excel sheet

First of all, we have to find all the columns and their data types in excel sheet.

Column Name | Data Type | can be NULL | Unique  
----------- | --------- | ----------- | ------   
Green500 Rank | INTEGER > 0 | NO | YES
Rank | INTEGER > 0 | NO | YES
Previous Rank | INTEGER > 0 | YES | NO
First Appearance | INTEGER > 0 | NO | NO
First Rank | INTEGER > 0 | NO | NO
Name | VARCHAR(255) | YES | NO
Computer | VARCHAR(255) | NO | NO
Site | VARCHAR(255) | NO | NO
Manufacturer | VARCHAR(255) | NO | NO
Country | VARCHAR(255) | NO | NO
Year | YEAR | NO | NO
Segment | VARCHAR(255) | NO | NO
Total Cores | INTEGER > 0 | NO | NO
Accelerator / Co-Processor Cores | INTEGER >= 0 | NO | NO
Rmax | REAL > 0 | NO | NO
Rpeak | REAL > 0 | NO | NO
Nmax | REAL >= 0 | NO | NO
Nhalf | REAL >= 0 | NO | NO
Power | REAL > 0 | NO | NO
Power Source | VARCHAR(255) | NO | NO
Mflops / Watt | REAL > 0 | NO | NO
Architecture | VARCHAR(255) | NO | NO
Processor | VARCHAR(255) | NO | NO
Processor Technology | VARCHAR(255) | NO | NO
Processor Speed | INTEGER > 0 | NO | NO
OS | VARCHAR(255) | NO | NO
OS Family | VARCHAR(255) | NO | NO
Accelerator / Co-Processor | VARCHAR(255) | YES | NO
Cores per Socker | INTEGER > 0 | NO | NO
Processor Generation | VARCHAR(255) | NO | NO
System Model | VARCHAR(255) | NO | NO
System Family | VARCHAR(255) | NO | NO
Interconnect Family | VARCHAR(255) | NO | NO
Interconnect | VARCHAR(255) | NO | NO
Region | VARCHAR(255) | NO | NO
Continent | VARCHAR(255) | NO | NO

we are going to use mysqli in php for creating tables.  

*(change these values for your own use)*  
*([create_tables.php](https://github.com/s-xync/psychic-computing-machine/blob/master/create_tables.php))*  
1. username = myuser  
2. password = mypassword  
3. sever = localhost  
4. dbname = pcm  

Some short forms that we are going to use..  
* i --> int  
* v --> varchar(255)  
* y --> year  
* r --> real  
* ai --> AUTO_INCREMENT  
* nn --> NOT NULL  
* un --> UNIQUE  
* d --> DEFAULT  
* pk --> PRIMARY KEY  
* fk (<table_name> - <column_name>) --> FOREIGN KEY <column_name> REFERENCES <table_name>(<column_name>)   

### Tables

1. **ranks**  
   This table contains all types of ranks and their appearances. Here *'green_rank'* column acts as index and so it is in auto increment. *'rank'* is the rank of the machine in green_500 database.

   * ranks --> green_rank, rank, previous_rank, first_appearance, first_rank  
     * green_rank - i, ai, pk  
     * rank - i > 0, nn, un  
     * previous_rank - i > 0  
     * first_appearance - i > 0, nn  
     * first_rank - i > 0, nn  

2. **details**  
   *'details'* table contains all details of the all computers. *'machine'* is the name of the machine and it can be null. *'locations'* table has all countries with corresponding region and continents listed which are indexed using *'location_id'*.  

   * locations --> location_id, country, region, continent  
     * location_id - i, ai, pk  
     * country - v, nn, un  
     * region - v, nn  
     * continent - v, nn  
   * details --> green_rank, machine, computer, site, manufacturer, location_id, year, segment, power_source  
     * green_rank - i, nn, un, fk (ranks - green_rank)  
     * machine - v  
     * computer - v, nn  
     * site - v, nn  
     * manufacturer - v, nn  
     * location_id - i, nn, fk (locations - location_id)  
     * year - y, nn  
     * segment - v, nn  
     * power_source - v, nn  

3. **numbers**  
   *'numbers'* table contains all the numerical information of all the computers. It is indexed using *'green_rank'*.  

   * numbers --> green_rank, total_cores, accelerator_cores, rmax, rpeak, nmax, nhalf, power, mflops_per_watt  
     * green_rank - i, nn, un, fk (ranks - green_rank)  
     * total_cores - i > 0, nn  
     * accelerator_cores - i >= 0, nn  
     * rmax - r > 0, nn  
     * rpeak - r > 0, nn  
     * nmax - r >= 0, nn  
     * nhalf - r >= 0, nn  
     * power - r > 0, nn  
     * mflops_per_watt - r > 0, nn

4. **geeky_details**  
   *'geeky_details'* table contains all geeky details of the computer that many does not want to know. *'accelerator'* is the name of the accelerator and it can be null if an accelerator is not present in the machine. The table is indexed using *'green_rank'*.  

   * geeky_details --> green_rank, architecture, processor, processor_technology, processor_speed, operating_system, operating_system_family, accelerator, cores_per_socket, processor_generation, system_model, system_family, interconnect, interconnect_family_id  
     * green_rank - i, nn, un, fk (ranks - green_rank)  
     * architecture - v, nn  
     * processor - v, nn  
     * processor_technology - v, nn  
     * processor_speed - i > 0, nn  
     * operating_system - v, nn  
     * operating_system_family - v, nn  
     * accelerator - v  
     * cores_per_socket - i > 0, nn  
     * processor_generation - v, nn  
     * system_model - v, nn  
     * system_family - v, nn  
     * interconnect - v, nn  
     * interconnect_family_id - v, nn  

6. **users**  
   *'users'* table contain all types of users if any. *'admin'* is the main type of user and *'admin'* is done by default during the creation of table itself. And the *'password'* is not stored as raw password but as the hashed password. We are using the **PASSWORD_BCRYPT** algorithm for hashing the password which creates a *60 character string* and we are storing it under column name of *'hash_password'* in the *'users'* table.  

   * users --> username, hash_password
     * username - v,nn,un
     * hash_password - v,nn

### Description
The main idea is that whenever there is an insertion into the database, first it is entered into *'ranks'* table where *'green_rank'* is auto generated for that particular row using auto increment on the *'green_rank'* column. That generated *'green_rank'* is used in other tables as a connection and referenced using foreign key to *'ranks'* table. There are a total of **34** attributes per machine.  

### Users
There are two types of users to this database.  
1. Admin  
2. End User  
**Admin** can insert data into database while **End User** can only see the results using his queries but not edit the database. Database access is strictly restricted to *Admin* using *username* and *password*. There is only **one** *Admin* that can modify the database.  

### Queries
Some queries on these tables are.  
* `SELECT D.computer FROM details D,ranks R WHERE R.rank='<input>' AND D.green_rank=R.green_rank;`  

* `SELECT R.rank FROM details D,ranks R,geeky_details G WHERE D.computer='<input>' AND R.first_rank='<input>' AND G.processor='<input>' AND D.green_rank=R.green_rank AND R.green_rank=G.green_rank;`  

* `SELECT R.rank,D.computer,G.processor,L.country,N.accelerator_cores FROM details D,ranks R,geeky_details G,numbers N,locations L WHERE N.total_cores='<input>' AND D.green_rank=R.green_rank AND R.green_rank=G.green_rank AND G.green_rank=N.green_rank AND L.location_id=D.location_id`  