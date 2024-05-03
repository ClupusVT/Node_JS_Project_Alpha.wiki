# Clone action: 

`git clone git@github.com:ClupusVT/Node_JS_Project_Alpha.git`

`npm install pg`

-------
# Running Command 

`C:\Program Files\PostgreSQL\16\bin\psql`

      
------- 
# Postgres Database Windows CMD

+ Login : `"C:\Program Files\PostgreSQL\16\bin\psql" -U postgres `

+ Login to specific database : `"C:\Program Files\PostgreSQL\16\bin\psql" -U postgres -d postgres`

+ Create database `createdb db_account`

+ Show all database: `\l; \d my_table `

-------
+ Create Schema:

`CREATE SCHEMA db_account;`


+ Create Specific database 

`CREATE TABLE account(id SERIAL PRIMARY KEY, username VARCHAR(50) NOT NULL, password VARCHAR(50) NOT NULL);`

`CREATE TABLE db_account.account(id SERIAL PRIMARY KEY, username VARCHAR(50) NOT NULL, password VARCHAR(50) NOT NULL);`

+ Add entry

`INSERT INTO db_account.account (username, password) VALUES ('user1', 'password123');`

+ Select all data 

`SELECT * FROM db_account.account ;`

+ Adding specific column 

`ALTER TABLE db_account.account ADD COLUMN email VARCHAR(255);`

`ALTER TABLE db_account.account ADD COLUMN role VARCHAR(255);`

+ Update data

`UPDATE db_account.account SET role = 'new_role', email = 'user1@example.com' WHERE username = 'user1';`


                 


