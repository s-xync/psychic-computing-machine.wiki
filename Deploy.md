<!-- SaiKumar Immadi -->
First of all open ***create_tables.php*** and change these values.  
User without root priveleges would be suggested.  
*username* = myuser  
*password* = mypassword  
*sever* = localhost  
*dbname* = pcm  

Then open your terminal and navigate to the directory where the *create_tables.php* file is present and then run  

`php create_tables.php`  

If no errors occur, you are offcially good to go.  
If you are using this file to test, uncomment the drop database part as it would also drop the database whenever you run the *create_tables.php* file which will be helpful.
