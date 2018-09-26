
### Migrating from MySQL
Migrating from MySQL to MongoDB via SSIS happens in the following steps.

To be able to make a connection to MySQL to fetch data from SSIS, and MySQL ODBC driver needs to be set up if it is not already. Below is an image of a set up MySQL ODBC driver in System DSN tab of ODBC Data Source Administrator window.
![MYSQL ODBC](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/SetupODBCDriver.JPG)
To set up MySQL ODBC driver follow this tutorial https://kb.iu.edu/d/amsw

Create a new Integration services Project in the Business intelligence section of Visual Studio and give it a name.

![create a new project](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/newproject.JPG)