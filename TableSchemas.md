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
   This table is the basic table and is used for everything.  
   * machines --> machine_id (i, ai, pk), machine_name (v, nn, un)  

2. ranks  
   This table contains all types of ranks and their appearances.  
   * ranks --> machine_id (i, nn, un, fk), green_rank (i>0, nn, un), rank (i>0, nn, un), previous_rank (i>0), first_appearance (i>0, nn), first_rank (i>0, nn)  

3. details  
   This tables contains all details of the all computers.  
   * computers --> computer_id (i, ai, pk), computer_name (v, nn, un)  
   * sites --> site_id (i, ai, pk), site_name (v, nn, un)  
   * manufacturers --> manufacturer_id (i, ai, pk), manufacturer_name (v, nn, un)  
   * countries --> country_id (i, ai, pk), country_name (v, nn, un)  
   * regions --> region_id (i, ai, pk), region_name (v, nn, un)  
   * continents --> continent_id (i, ai, pk), continent_name (v, nn, un)  
   * segments --> segment_id (i, ai, pk), segment_name (v, nn, un)  
   * power_sources --> power_source_id (i, ai, pk), power_source_name (v, nn, un)  
   * details --> machine_id (i, nn, un, fk), computer_id (i, nn, fk), site_id (i, nn, fk), manufacturer_id (i, nn, fk), country_id (i, nn, fk), region_id (i, nn, fk), continent_id (i, nn, fk), year (y, nn), segment_id (i, nn, fk), power_source_id (i, nn, fk)  

4. numbers  
   This table contains all the numerical information of all the computers.  
   * numbers --> machine_id (i, nn, un, fk), total_cores (i>0, nn), accelerator_cores (i>=0, nn), rmax (r>0, nn), rpeak (r>0, nn), nmax (r>=0, nn), nhalf (r>=0, nn), power (r>0, nn), mflops_per_watt (r>0, nn)  

5. geeky_details  
   This table contains all geeky details of the computer that nobody wants to know.  
   * architectures --> architecture_id (i, ai, pk), architecture_name (v, nn, un)  
   * processors --> processor_id (i, ai, pk), processor_name (v, nn, un)  
   * processor_technologies --> processor_technology_id (i, ai, pk), processor_technology_name (v, nn, un)  
   * operating_systems --> operating_system_id (i, ai, pk), operating_system_name (v, nn, un)  
   * operating_system_families --> operating_system_family_id (i, ai, pk), operating_system_family_name (v, nn, un)  
   * accelerators --> accelerator_id (i, ai, pk), accelerator_name (v, nn, un)  
   * processor_generations --> processor_generation_id (i, ai, pk), processor_generation_name (v, nn, un)  
   * system_models --> system_model_id (i, ai, pk), system_model_name (v, nn, un)  
   * system_families  --> system_family_id (i, ai, pk), system_family_name (v, nn, un)  
   * interconnects --> interconnect_id (i, ai, pk), interconnect_name (v, nn, un)  
   * interconnect_families --> interconnect_family_id (i, ai, pk), interconnect_family_name (v, nn, un)  
   * geeky_details --> machine_id (i, nn, un, fk), architecture_id (i, nn, fk), processor_id (i, nn, fk), processor_technology_id (i, nn, fk), processor_speed (i>0, nn), operating_system_id (i, nn, fk), operating_system_family_id (i, nn, fk), accelerator_id (i, nn, fk), cores_per_socket (i>0, nn), processor_generation_id (i, nn, fk), system_model_id (i, nn, fk), system_family_id (i, nn, fk), interconnect_id (i, nn, fk), interconnect_family_id (i, nn, fk)  
