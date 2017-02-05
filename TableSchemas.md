<!-- SaiKumar Immadi-->
## Designing Table Schema
#### we are going to design schema for the data provided in the excel sheet

First of all, we have to find all the columns and their data types in excel sheet.

Column Name | Data Type | can be NULL | Unique
----------- | --------- | ----------- | ---- | ------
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
(change these values for your own use) (create_tables.php)
username = myuser  
password = mypassword  
sever = localhost  
dbname = pcm  

Some short forms we are going to use..  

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
   This table is the basic table and is used for everything.  
   All the tables are connected using machine_id and green_rank is unique for every machine.

   * machines --> machine_id (i, ai, pk), green_rank (i, nn, un)  

2. ranks  
   This table contains all types of ranks and their appearances except green_rank which is present in the machine table.

   * ranks --> machine_id (i, nn, un, fk), rank (i>0, nn, un), previous_rank (i>0), first_appearance (i>0, nn), first_rank (i>0, nn)  

3. details  
   This tables contains all details of the all computers.  
   machine is the name of the machine and it can be null.

   * details --> machine_id (i, nn, un, fk), machine (v), computer (v, nn), site (v, nn), manufacturer (v, nn), country (v, nn), region (v, nn), continent (v, nn), year (y, nn), segment (v, nn), power_source (v, nn)  

4. numbers  
   This table contains all the numerical information of all the computers.  

   * numbers --> machine_id (i, nn, un, fk), total_cores (i>0, nn), accelerator_cores (i>=0, nn), rmax (r>0, nn), rpeak (r>0, nn), nmax (r>=0, nn), nhalf (r>=0, nn), power (r>0, nn), mflops_per_watt (r>0, nn)  

5. geeky_details  
   This table contains all geeky details of the computer that many does not want to know.  
   accelerator is the name of the accelerator and it can be null if an accelerator is not present in the machine.  

   * geeky_details --> machine_id (i, nn, un, fk), architecture (v, nn), processor (v, nn), processor_technology (v, nn), processor_speed (i>0, nn), operating_system (v, nn), operating_system_family (v, nn), accelerator (v), cores_per_socket (i>0, nn), processor_generation (v, nn), system_model (v, nn), system_family (v, nn), interconnect (v, nn), interconnect_family_id (v, nn)
