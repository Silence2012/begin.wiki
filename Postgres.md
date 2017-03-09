# login as system user
### psql is the command to enter the interactive monitor, add -u postgres tells sudo to execute psql as the system's postgres user
    sudo -u postgres psql
    $ psql -f update_table.sql -d db_name -U db_user_name -h 127.0.0.1 -p 5433
    CREATE USER dev WITH PASSWORD 'dev';
    CREATE DATABASE test_development;
    GRANT ALL PRIVILEGES ON DATABASE test_development to dev;
    ALTER ROLE dev CREATEROLE CREATEDB;

