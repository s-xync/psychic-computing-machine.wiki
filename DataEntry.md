<!-- SaiKumar Immadi -->
## Entering Data into Database  
#### Entering Data into Database can be of two types
**1. Bulk load many rows from excel sheet**  
      The code for this is in the form `import_csv` in [Data Entry](https://github.com/s-xync/psychic-computing-machine/blob/master/served/data_entry.php). This form is attached to the submit button with name `submitb`. Once the submit button is pressed, post request is sent and the php executes and inserts the rows of data into the database.  
**2. Enter single row**  
      The code for this is in the form `row_entry` in [Data Entry](https://github.com/s-xync/psychic-computing-machine/blob/master/served/data_entry.php). This form is attached to the submit button with name `submitr`. Once the submit button is pressed, post request is sent and the php executes and inserts the record data into the database.  

**\* These will work only after admin logging in. Without admin logging in, he cannot modify the database.**

##### Forms  
1. `import_csv`  
   This form asks admin for a csv file which is **properly formatted** and every **single quote escaped** and also **without the first row**. For example the well formatted csv file for this database is [green500list.csv](https://raw.githubusercontent.com/wiki/s-xync/psychic-computing-machine/green500list.csv). This [green500list.csv](https://raw.githubusercontent.com/wiki/s-xync/psychic-computing-machine/green500list.csv) can be viewed in excel format [here](https://github.com/s-xync/psychic-computing-machine/blob/master/green500list.csv).  
2. `row_entry`  
   This form asks admin for entering the data row wise without bulk loading. All **35 column values** are asked in this form.  
Both these forms are asked in same file [Data Entry](https://github.com/s-xync/psychic-computing-machine/blob/master/served/data_entry.php) and the page can be accessed from browser using `hostname/data_entry.php` if the file is placed in root directory of the server.  

*(change these values for your own use)*  
*([data_entry.php](https://github.com/s-xync/psychic-computing-machine/blob/master/served/data_entry.php))*  
1. username = myuser  
2. password = mypassword  
3. sever = localhost  
4. dbname = pcm  

######IMPORATANT POINTS  
Before converting the xlsx file to csv, check for double quotes(") and change those to something else.  
After converting the xlsx file to csv, check for single quotes(') and escape them(\').  
