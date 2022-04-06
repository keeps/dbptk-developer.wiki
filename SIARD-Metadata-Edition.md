# SIARD Metadata Edition

## Use case

Every description field in metadata file can be altered to add more context to the SIARD itself. Allowing users to have a better understand of what the meaning of some table was. For instance, a database have a set of tables and one of those tables have three columns named c1, c2 and c3, from those values it is impossible to infer what kind of data those columns may hold. After the migration process you can edit the SIARD metadata and add description for those three columns improving the database context.

## How to use

To show the list of fields that are available for editing:

```text
dbptk edit --import-file <path-to-siard>
```

To set some description:

```text
dbptk edit --import-file <path-to-siard> [--set key value]
```

## Example

```text
dbptk edit --import-file sakila.siard
   Listing SIARD metadata of sakila.siard
   Importing SIARD version 2.1
     --set dbname              'sakila'
     --set description         'unspecified'
     --set archiver            'unspecified'
     --set archiverContact     'unspecified'
     --set dataOwner           'unspecified'
     --set dataOriginTimespan  'unspecified'
     --set producerApplication 'Database Preservation Toolkit (version 2.9.6)'
     --set archivalDate        '2020-10-07+00:00'
     --set clientMachine       'mguimaraes (fetched automatically)'
     --set databaseProduct     'MySQL 5.6.49'
     --set connection          ''
     --set databaseUser        ''
     (...)
```

```text
dbptk edit --import-file sakila.siard --set dbname 'new_database_name'
```
