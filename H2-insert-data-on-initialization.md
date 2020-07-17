Once you've accessed the H2 console on your browser, you should be able to create tables and insert dummy data.

Setting up tables and data:

1. Open the schema or ddl SQL file in the revoverflow-backend/src/main/resources/h2-sql/ directory.
2. Copy the entire file, and paste it into the H2 console.

<img src="https://i.imgur.com/0UZAemN.jpg" width="75%" height="75%">

Make sure you highlight all contents of the SQL file

3. Select all of the sql queries you just pasted into the console, then press the 'Run Selected' above it.

<img src="https://i.imgur.com/mCS64K6.png" width="75%" height="75%">

Make sure you highlight everything before press the button, you should see the output below the console

4. Next, open the corresponding sql file (open data.sql if you pasted the schema.sql file, or open the dml.sql file if you pasted the ddl.sql file).
5. Repeat steps 2 & 3 with data.sql or ddl.sql, make sure that ALL THE CODE INSIDE THE H2 CONSOLE IS HIGHLIGHTED BEFORE PRESSING RUN SELECTED OR YOU WILL GET AN ERROR.

Notes:
* The schema.sql and data.sql files are solely for messing around with. If you want to experiment with SQL queries, these are the files you want to use.
* The ddl.sql and dml.sql files are for the actual dummy data you can use to test the application with.
* You should only have to run the ddl.sql/schema.sql file once to create the tables. You will have to re-insert the data from the dml.sql/data.sql file every time you restart the server.
* Feel free to add your own custom data. Just make sure for the sake of consistency you make your own SQL files for anything you want to add, and put them in the h2-sql folder. DO NOT MODIFY THE SQL FILES ALREADY IN PLACE.

Known Issues:

* Column constraint not null may give you some issues if you try to alter tables, especially when using foreign keys.