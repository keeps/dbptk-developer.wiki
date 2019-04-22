## External LOBs Filter Module use case

This filter module is used between import and export modules to retrieve external LOBs that are references by columns ion the database.

### How to use

Using the information present in the [Application usage](https://github.com/keeps/db-preservation-toolkit/wiki/Application-usage):

* Use any import and export modules supported and the external-lobs filter module. Example:

```
  java -jar dbptk-app.jar --import mysql --import-hostname 127.0.0.1 --import-database the_db --import-username the_user --import-password the_password --export siard-2 --export-file the_siard_file.siard --filter external-lobs --filter1-reference-type file-system --filter1-column-list the_list_file.txt --filter1-base-path /base/path
```

* In the example above, the referenced file 'the_list_file.txt' which contains the list of columns that point to external LOBs should obey the following syntax (same as the file exported from the list tables module):

```
schema_name.table_name{column_name;other_column_name;}
schema_name.other_table_name{another_column_name;}
```

### Available reference type strategies


#### Local File System

Name: file-system

Used when LOBs referenced in the database are present on local file system

```
-f<n>cl, --filter<n>-column-list=value    (required) file with the list of columns that refer to external LOBs 
-f<n>t, --filter<n>-reference-type=value    (required) type of the references found in the listed columns
-f<n>bp, --filter<n>-base-path=value    (optional) base path to use in case columns contain relative paths
```

Example:

```
  java -jar dbptk-app.jar --import mysql --import-hostname 127.0.0.1 --import-database the_db --import-username the_user --import-password the_password --export siard-2 --export-file the_siard_file.siard --filter external-lobs --filter1-reference-type file-system --filter1-column-list the_list_file.txt --filter1-base-path /base/path
```

-----

#### Dev notes:

* If the database has more than one type of reference to external lobs, this filter can be invoked more than once, with different parameters, as long as the strategy to retrieve those kinds of references is implemented. Example with file system and ftp references:

```
  java -jar dbptk-app.jar --import mysql --import-hostname 127.0.0.1 --import-database the_db --import-username the_user --import-password the_password --export siard-2 --export-file the_siard_file.siard --filter external-lobs,external-lobs --filter1-reference-type file-system --filter1-column-list the_list_file-system.txt --filter2-reference-type ftp --filter2-column-list the_list_ftp.txt --filter2-username user --filter2-password pass
```

