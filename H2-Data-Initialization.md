Once you've accessed the H2 console on your browser, you should be able to create tables and insert dummy data.

Setting up tables and data:

1. Open the schema or ddl.sql file in the revoverflow-backend/src/main/resources/h2-sql directory.
2. Copy the entire file, and paste it into the H2 console.

<img src="https://i.imgur.com/0UZAemN.jpg" width="75%" height="75%">

Make sure you highlight all contents of the SQL file

3. Select all of the sql queries you just pasted into the console, then press the 'Run Selected' above it.

<img src="https://i.imgur.com/mCS64K6.png" width="75%" height="75%">

4. If you created the tables using the ddl.sql file you can insert the data using the dml.sql file. Otherwise you're good to go.
### Notes:
* Do not use the data.sql file in the resources package(src/main/resources), as that's used for initializing the user data and will run automatically when the server starts up. Just use the users on that table, do not add any more users in the data.sql file, any other SQL file, or through the H2 console. If you do you will be adding new users to the RSS database, not the local database.
* The schema.sql is solely for messing around with. If you want to experiment with SQL queries, this is the file you want to use.
* The ddl.sql and dml.sql files represent the actual table structure and data for the project (files should only be updated to meet client-side testing needs).
* You should only have to run the ddl.sql/schema.sql file once to create the tables.
* You can insert your own data into the H2 database using the H2 console on your web browser (localhost:8080/h2-console).
* The way the datasource url is configured in the application.properties file right now has it so that the database is being stored in the C drive in a folder called 'test'. If you're a Mac or Linux user, you'll have to remove the 'C:' file from the url in the properties file.

### Known Issues:

* Column constraint not null may give you some issues if you try to alter tables, especially when using foreign keys.