## List Tables Module use case

This module is used together with SIARD-1 and SIARD-2 modules to control which schemas and tables are saved in the SIARD file.

### How to use

Using the information present in the [Application usage](https://github.com/keeps/db-preservation-toolkit/wiki/Application-usage):

* Use DBMS import module and List tables export module;
* List tables export module should produce the file that was specified in the command line parameter;
  * This file should contain a list of schemas and tables contained in the database, one per line;
  * The file should be edited so that it only contains the schemas and tables that should be converted to siard;
  * The file should be manually edited, however, doing anything else besides removing some lines may result in errors later on.
* Use DBMS import module and SIARD-1 (or SIARD-2) export module, specifying the file created by the `list tables` module in the `export-table-filter` parameter
* The created SIARD file should contain only the selected schemas and tables.