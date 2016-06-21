## List Tables Module use case

This module is used together with SIARD-1 and SIARD-2 modules to control which schemas and tables are saved in the SIARD file.

### How to use

Using the information present in the [Application usage](https://github.com/keeps/db-preservation-toolkit/wiki/Application-usage):

* Use DBMS import module and List tables export module. Example for the mysql *sakila* demo database:

```
  java -jar dbptk-app-2.0.0.jar --import=mysql import-hostname=127.0.0.1 --import-database=sakila --import-username=the_user --import-password=the_password --export=list-tables --export-file=table_list_file_name
```

* List tables export module should produce the file that was specified in the command line parameter (in the previous example it would be named `table_list_file_name`). This file contains a list of schemas and tables contained in the database, one per line. Example:

```
sakila.actor
sakila.address
sakila.category
sakila.city
sakila.country
sakila.customer
sakila.film
sakila.film_actor
sakila.film_category
sakila.film_text
sakila.inventory
sakila.language
sakila.payment
sakila.rental
sakila.staff
sakila.store
```

  * The file should be edited so that it only contains the schemas and tables that should be converted to siard. For example, to select the tables `film` and `customer` you should remove all the other table names from that file, obtaining this file:

```
sakila.customer
sakila.film
```

  * The file should be manually edited, however, doing anything else besides removing some lines may result in errors later on.

* Use DBMS import module and SIARD-1 (or SIARD-2) export module, specifying the file created by the `list tables` module in the `export-table-filter` parameter. Example for the mysql *sakila* demo database, and the previously created table list:

```
  java -jar dbptk-app-2.0.0.jar --import=mysql import-hostname=127.0.0.1 --import-database=sakila --import-username=the_user --import-password=the_password --export=siard-2 --export-file=sakila.siard
```

* The created SIARD file should contain only the selected schemas and tables.
