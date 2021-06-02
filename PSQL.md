for basic help 

psql --help - for help

help - for help

\\? - for help

\l - list databases

CREATE DATABASE [database name];  - create a database

psql -h [host] -p [port(5432)] -U [username] [name of database] - connect to existing database

\c [database name] - connect to existing database

DROP DATABASE [database name]; - delete a database

\d+ - list tables


pg_dump --help - for help

pg_dump -Fc -h [hostname] -U [username] [target database] -f [filename to save to] - backup of database

create new database

pg_restore -d [database name to restore to] -h [hostname] -U [username] [path to backup file] - restore database to newly created empty one from previously created dump file






