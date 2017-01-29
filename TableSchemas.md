[comment]: <> (changing this whole file with just this comment commit.
## Designing Table Schema
#### we are going to design schema for the data provided in the excel sheet

First of all, we have to find all the columns and their data types in excel sheet.

Column Name | Data Type | Extra Table ( PK / FK ) | can be NULL | Unique
----------- | --------- | ----------- | ---- | ------
Green500 Rank | INTEGER > 0 | NO | NO | YES
Rank | INTEGER > 0 | NO | NO | YES
Previous Rank | INTEGER > 0 | NO | YES | NO
First Appearance | INTEGER > 0 | NO | NO | NO
First Rank | INTEGER > 0 | NO | NO | NO
Name | VARCHAR(255) | YES | NO | YES
Computer | VARCHAR(255) | YES | NO | NO
Site | VARCHAR(255) | YES | NO | NO
Manufacturer | VARCHAR(255) | YES | NO | NO
Country | VARCHAR(255) | YES | NO | NO
Year | YEAR | NO | NO | NO
Segment | VARCHAR(255) | YES | NO | NO
Total Cores | INTEGER > 0 | NO | NO | NO
Accelerator / Co-Processor Cores | INTEGER >= 0 | NO | NO | NO
Rmax | REAL > 0 | NO | NO | NO
Rpeak | REAL > 0 | NO | NO | NO
Nmax | REAL >= 0 | NO | NO | NO
Nhalf | REAL >= 0 | NO | NO | NO
Power | REAL > 0 | NO | NO | NO
Power Source | VARCHAR(255) | YES | NO | NO
Mflops / Watt | REAL > 0 | NO | NO | NO
Architecture | VARCHAR(255) | YES | NO | NO
Processor | VARCHAR(255) | YES | NO | NO
Processor Technology | VARCHAR(255) | YES | NO | NO
Processor Speed | INTEGER > 0 | NO | NO | NO
OS | VARCHAR(255) | YES | NO | NO
OS Family | VARCHAR(255) | YES | NO | NO
Accelerator / Co-Processor | VARCHAR(255) or None | YES | NO | NO
Cores per Socker | INTEGER > 0 | NO | NO | NO
Processor Generation | VARCHAR(255) | YES | NO | NO
System Model | VARCHAR(255) | YES | NO | NO
System Family | VARCHAR(255) | YES | NO | NO
Interconnect Family | VARCHAR(255) | YES | NO | NO
Interconnect | VARCHAR(255) | YES | NO | NO
Region | VARCHAR(255) | YES | NO | NO
Continent | VARCHAR(255) | YES | NO | NO

we are going to use mysqli in php for creating tables.  
(change these values for your own use)  
username = myuser  
password = mypassword  
sever = localhost  
dbname = pcm  

### Tables
some short forms  

pk --> PRIMARY KEY  
fk --> FOREIGN KEY  
ai --> AUTO_INCREMENT  
nn --> NOT NULL  
un --> UNIQUE  
d --> DEFAULT
i --> int  
v --> varchar(255)  
y --> year  
r --> real  

1. names --> id(i,pk,ai),name(v,nn,un)  
name has to be unique and should not be null while id is the primary key as it should also be not null and unique and also it is needed quite often. name is what used when entry of data and id is what used during retrieval of data.

2. green_ranks --> id(i,nn,un,fk),green_rank(i>0,nn,un)  
id has to be unique and should not be null and is a foreign key referencing id from names table while green_rank has to be unique and not null and should be greater than zero.

3. ranks --> id(i,nn,un,fk),rank(i>0,nn,un)  
id has to be unique and should not be null and is a foreign key referencing id from names table while rank has to be unique and not null and should be greater than zero.

4. previous_ranks --> id(i,nn,un,fk),previous_rank(i>0)  
id has to be unique and should not be null and is a foreign key referencing id from names table while previous_rank need not be unique and can be null and should be greater than zero.

5. first_appearances --> id(i,nn,un,fk),first_appearance(i>0,nn)  
id has to be unique and should not be null and is a foreign key referencing id from names table while first_appearance need not be unique and can not null and should be greater than zero.

6. first_ranks --> id(i,nn,un,fk),first_rank(i>0,nn)  
id has to be unique and should not be null and is a foreign key referencing id from names table while first_rank need not be unique and can not null and should be greater than zero.

7. computer_names --> computer_id(i,pk,ai),computer_name(v,nn,un)  
computer_name need to be unique and should not be null while computer_id is the primary key as it should also be not null and unique and also it is needed quite often. computer_name is what used when entry of data and computer_id is what used during retrieval of data.

8. computers --> id(i,fk,nn,un),computer_id(i,fk,nn)  
id is a foreign key from referencing id from names table where as computer_id is also a foreign key referencing computer_id from computer_names table.

9. site_names --> site_id(i,pk,ai),site_name(v,nn,un)  
site_name need to be unique and should not be null while site_id is the primary key as it should also be not null and unique and also it is needed quite often. site_name is what used when entry of data and site_id is what used during retrieval of data.

10. sites --> id(i,fk,nn,un),site_id(i,fk,nn)  
id is a foreign key from referencing id from names table where as site_id is also a foreign key referencing site_id from site_names table.

11. manufacturer_names --> manufacturer_id(i,pk,ai),manufacturer_name(v,nn,un)  
manufacturer_name need to be unique and should not be null while manufacturer_id is the primary key as it should also be not null and unique and also it is needed quite often. manufacturer_name is what used when entry of data and manufacturer_id is what used during retrieval of data.

12. manufacturers --> id(i,fk,nn,un),manufacturer_id(i,fk,nn)  
id is a foreign key from referencing id from names table where as manufacturer_id is also a foreign key referencing manufacturer_id from manufacturer_names table.

13. country_names --> country_id(i,pk,ai),country_name(v,nn,un)  
country_name need to be unique and should not be null while country_id is the primary key as it should also be not null and unique and also it is needed quite often. country_name is what used when entry of data and country_id is what used during retrieval of data.

14. countries --> id(i,fk,nn,un),country_id(i,fk,nn)  
id is a foreign key from referencing id from names table where as country_id is also a foreign key referencing country_id from country_names table.

15.
