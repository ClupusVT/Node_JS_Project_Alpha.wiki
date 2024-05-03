Clone action: `git clone git@github.com:ClupusVT/Node_JS_Project_Alpha.git`
      
------- 
Postgres Database Windows CMD

+ Login : `"C:\Program Files\PostgreSQL\16\bin\psql" -U postgres `

+ Create database `createdb db_account`

+ Show all database: `\l; \d my_table `

-------
+ Create Specific database 

`CREATE TABLE db_account (id SERIAL PRIMARY KEY, username VARCHAR(50) NOT NULL, password VARCHAR(50) NOT NULL);`

+ Add entry

`INSERT INTO db_account (username, password) VALUES ('user1', 'password123');`

+ Select all data 

`SELECT * FROM db_account ;`


                 


