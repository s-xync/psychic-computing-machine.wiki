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

some short forms  

i --> int  
v --> varchar(255)  
y --> year  
r --> real  
ai --> AUTO_INCREMENT  
nn --> NOT NULL  
un --> UNIQUE  
d --> DEFAULT
pk --> PRIMARY KEY  
fk --> FOREIGN KEY  

### Tables

1. machines  
   * machines --> machine_id(i,ai,pk), machine_name(v,nn,un)  
   This table is the basic table and is used for everything.  

2. ranks  
   * ranks --> machine_id(i,nn,un,fk), green_rank(i>0,nn,un), rank(i>0,nn,un), previous_rank(i>0), first_appearance(i>0,nn), first_rank(i>0,nn)  


3.
