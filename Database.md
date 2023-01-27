
## Database Structure
This is the Database structure we came up with for our project.

![MuehleDb](https://user-images.githubusercontent.com/104972638/214590636-1e38aa9d-0284-4fa5-b31f-4e24385da013.png)


**We used mySQL for this project, but it should also work with other relational databases.**
> ⚠️  **Keep in mind that you need to install the right packages if you would like to use another database!**

[Home Page](https://github.com/Benhatsdrauf/MuehleOnline/wiki)

## Run migration from Backend

To run a migration, the database connection in the **.env** file has to be set and the database has to already exist.

To run the migrations you have to open a console and change directory to the backend. From there you simply run
```
php artisan migrate:refresh
```
and now all the tables should have been created.
