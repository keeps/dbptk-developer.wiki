## List Tables Module use case

This module is used together with SIARD-1 and SIARD-2 modules to control which schemas and tables are saved in the SIARD file.

### How to use

Using the information present in the [Application usage](https://github.com/keeps/db-preservation-toolkit/wiki/Application-usage):

* Use DBMS import module and List tables export module. Example for the mysql *sakila* demo database:

```
  java -jar dbptk-app.jar --import=mysql --import-hostname=127.0.0.1 --import-database=sakila --import-username=the_user --import-password=the_password --export=list-tables --export-file=table_list_file_name
```

* List tables export module will produce the file that was specified in the command line parameter (in the previous example it would be named `table_list_file_name`). This file contains a list of schemas, tables and columns contained in the database, one per line. Example:

```
sakila.actor{actor_id;first_name;last_name;last_update;}
sakila.address{address_id;address;address2;district;city_id;postal_code;phone;last_update;}
sakila.category{category_id;name;last_update;}
sakila.city{city_id;city;country_id;last_update;}
sakila.country{country_id;country;last_update;}
sakila.customer{customer_id;store_id;first_name;last_name;email;address_id;active;create_date;last_update;}
sakila.film{film_id;title;description;release_year;language_id;original_language_id;rental_duration;rental_rate;length;replacement_cost;rating;special_features;last_update;}
sakila.film_actor{actor_id;film_id;last_update;}
sakila.film_category{film_id;category_id;last_update;}
sakila.film_text{film_id;title;description;}
sakila.inventory{inventory_id;film_id;store_id;last_update;}
sakila.language{language_id;name;last_update;}
sakila.payment{payment_id;customer_id;staff_id;rental_id;amount;payment_date;last_update;}
sakila.rental{rental_id;rental_date;inventory_id;customer_id;return_date;staff_id;last_update;}
sakila.staff{staff_id;first_name;last_name;address_id;picture;email;store_id;active;username;password;last_update;}
sakila.store{store_id;manager_staff_id;address_id;last_update;}
```

  * The file should be edited so that it only contains the schemas, tables and columns that should be converted to siard. For example, to select the tables `film` and `customer` you should remove all the other table names from that file, and you can also remove some of the columns, ending up with a list like this:

```
sakila.customer{first_name;last_name;email}
sakila.film{title;description}
```

  * The file should be manually edited, however, only entire lines or column names can be removed.

* Use DBMS import module and SIARD-1 (or SIARD-2) export module, specifying the file created by the `list tables` module in the `export-table-filter` parameter. Example for the mysql *sakila* demo database, and the previously created table list:

```
  java -jar dbptk-app.jar --import=mysql import-hostname=127.0.0.1 --import-database=sakila --import-username=the_user --import-password=the_password --export=siard-2 --export-file=sakila.siard --export-table-filter=table_list_file_name
```

* The created SIARD file should contain only the selected schemas, tables and columns.
