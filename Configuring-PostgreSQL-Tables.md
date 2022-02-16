## Heroku Postgres Database

The following Bash script will configure the PostgreSQL tables expected by the application.

```Bash
#!/bin/bash

# Enter heroku's psql shell and recreate tables
heroku pg:psql

create table floorspreus ( shelves json NOT NULL, floor int NOT NULL, mincode varchar(8) NOT NULL ) ;

create table booklist IF NOT EXISTS (
    isbn VARCHAR(16) PRIMARY KEY,
    author VARCHAR(50),
    title VARCHAR(150),
    call_no VARCHAR(40)
);

\q
```

## Local Postgres Database

If setting up a database on your own machine, consider the following alternative script:

```Bash
#!/bin/bash

# Enter local psql shell and recreate tables (requires sudo access)
sudo -u postgres psql

create table floorspreus ( shelves json NOT NULL, floor int NOT NULL, mincode varchar(8) NOT NULL ) ;

create table booklist IF NOT EXISTS (
    isbn VARCHAR(16) PRIMARY KEY,
    author VARCHAR(50),
    title VARCHAR(150),
    pub_year INT,
    call_no VARCHAR(40)
);

\q