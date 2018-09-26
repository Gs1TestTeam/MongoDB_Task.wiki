
### Migrating from MySQL
Migrating from MySQL to MongoDB via SSIS happens in the following steps.

To be able to make a connection to MySQL to fetch data from SSIS, and MySQL ODBC driver needs to be set up if it is not already. Below is an image of a set up MySQL ODBC driver in System DSN tab of ODBC Data Source Administrator window.
![MYSQL ODBC](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/SetupODBCDriver.JPG)
To set up MySQL ODBC driver follow this tutorial https://kb.iu.edu/d/amsw

Create a new Integration services Project in the Business intelligence section of Visual Studio and give it a name.

![create a new project](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/newproject.JPG)


In the new project add a Data Flow Task to the project(drag and drop from the SSIS Toolbox). 
Click on the Data Flow Task, and when in "Data Flow Task" window, add an ADO NET Source.

![add an ado net source](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step1ADOnetsource.JPG)
Right click on ADO NET source and click "Edit". 
In the ADO.Net Source Editor select "New...", and in the "Configure ADO.Net Connection Manager" select "New...", to add a new connection.

In the "Connection Manager", select the provider as ".Net Providers\MySQL Data Provider" and fill out the form with server name, database name, port number, user id and password for the mySQL server. 
![mysql connection](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step2mySqlConnect.jpg)

Click "test connection" to test if it works, then click "ok" in the "Configure ADO.Net Connection Manager".

Back in the "ADO.Net Source Editor" you will now see the connection you just created listed as the ADO.NET connection manager. Select "data access mode" as "SQL command", and write the SQL command to extract ordered data using an ORDER BY clause.

![getting mysql data](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step3getdatafromMySql.jpg)

If the data being migrated into MongoDB will be put in a parent-child document structure, create a second connection for the embedded child table (1 connection per table). In this case we will me migrating two tables, one will have some information about people uniquely identified by field "ID", and another table about the hobbies of these people, connected by field "resident" as foreign key to the first table.

![multiple tables](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step4MultipleTableSources.jpg)

For both ADO NET Sources, right click each ADO NET Source and select "Show Advanced Editor...". In advanced editor window select "Input and Output Properties" tab, click on "ADO NET Source Output" and set IsSorted to True in the "common properties".

![set IsSorted key](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step5setIsSortedKey.jpg)

Expand "ADO NET Source Output" and "Output Columns". Click on the column sorted by in SQL statement (in this case "ID") and set SortKeyPosition to indicate the order it was sorted in, in this case "1". 

![sortkey position parent](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step6sortkeypositionsetParent.jpg)

Do the same in the ADO Source for child table, but since child table was sorted by field "resident"(the foreign key), click on the field "resident" and set SortKeyPosition to "1".
In cases where the data was sorted in descending order this field would be set as a negative value, and if data was sorted by multiple columns, SortKeyPosition for each column should be set to indicate sorting order, such as 1 for the first, -2 for second descending, 3 for last ascending. Unsorted columns should be set to 0.


Next, Join the tables by a Merge Join component and connect the parent source output to it by dragging the blue arrow. An "Input Output Selection" window appears. Select "Merge Join Left Input" and click "Ok"

![merge join tables](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/Step7mergetables.JPG)

Drag the blue arrow from ADO NET Source 2 to connect it to the Merge Join component.
Next, right click and choose "Edit" on the Merge Join component. Select "Left Outer Join" as join type. Select all columns on both tables.  

![configure join](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step8configurejoin.JPG)

Add a JSON Transform component and connect the results of the merge Join to it. Click the JSON Transform component to open the "JSON Generator Transform" Window. The result of the Merge Join is the root datasource.  Click on "Mappings" then click on "insert new element under selected node" icon to open the "Add/Edit Attribute" window. Select "Add Multiple (Bound)" to add multiple records, and check off the boxes of the columns you want to add.

![create json mapping](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step9jsongeneratorA.JPG)

To add a nested table, first create an attribute to store it in. Click on "Mappings" then click on "insert new element under selected node", and in the "Add/Edit Attribute" window select the "Unbound nested attribute" box, and write it's name in the "Output Alias" box.

![create attribute for nested table](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step9jsongeneratorB.JPG)

Click the "edit selected item" icon, and check off the boxes of the columns that should be in the nested table.

![map nested table](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step9jsonGeneratorC.jpg)

The completed nested JSON mapping should look like this:

![json mapping](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step9jsongeneratorD.JPG)

Add a ZS MongoDB Destination component, and connect the output of the JSON Transform to it. Refer to the MS SQL Migration tutorial for configuring a MongoDB connection. The final product should look like this:

![final chart](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/step10MySQLtoMongoDBviaSSIS.JPG)

Click "Start" to run the migration.

