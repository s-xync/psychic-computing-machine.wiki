<!-- SaiKumar Immadi -->
First of all open ***create_tables.php*** and change these values.  
User without root priveleges would be suggested.  
*username* = myuser  
*password* = mypassword  
*sever* = localhost  
*dbname* = pcm  

Then open your terminal and navigate to the directory where the *create_tables.php* file is present and then run  

`php create_tables.php`  

If no errors occur, you are officially good to go.  
If you are using this file to **test**, uncomment the drop database part as it would drop the database whenever you run the `create_tables.php` file which will be helpful.  
Running the above command creates *six tables* of which one is *'users'* table. This *'users'* table is automatically filled with one row that is *'admin'*.  

Now put the files to be served in server's home folder. If it is a personal computer, the *root directory* of *Apache Server* would be `/var/www/html/`. So we create another folder in there named `pcm` and then put the files in the folder.  
Now open the browser and in the address bar, type `localhost/pcm/userauth.php` after successful login, you will be redirected to `localhost/pcm/data_entry.php` where the data can be entered using the *bulk loading* or *row entry*.  
For *bulk loading*, the **CSV**(**C**omma **S**eperated **V**alues) file needs to be well formatted like  
* removing the first row with the column names  
* escaping the commas in the data  

For example the well formatted csv file for this database is [green500list.csv](https://raw.githubusercontent.com/wiki/s-xync/psychic-computing-machine/green500list.csv). This [green500list.csv](https://raw.githubusercontent.com/wiki/s-xync/psychic-computing-machine/green500list.csv) can be viewed in excel format [here](https://github.com/s-xync/psychic-computing-machine/blob/master/green500list.csv).  