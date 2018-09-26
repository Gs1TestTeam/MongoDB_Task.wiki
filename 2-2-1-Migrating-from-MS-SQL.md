### Data Migration using SSIS

We can use SSIS to migrate data from SQL Server to MongoDB.

Steps to follow for Migration:

> Prerequisite: Must have [Visual Studio 2017](https://visualstudio.microsoft.com/) installed.

 - Download and Install [SQL Server 2014 ](https://www.microsoft.com/en-ca/download/details.aspx?id=42299)

 - Download and Install [CData SSIS Component](https://www.cdata.com/drivers/mongodb/download/ssis/)

 - Download and Install [SSDT](https://docs.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt?view=sql-server-2017#ssdt-for-vs-2017-standalone-installer)

 - Alternatively, we can also download & install [ZappySys's SSIS PowerPack](https://zappysys.com/products/ssis-powerpack/)
 and download individual MongoDB Components.

### How to create a SSIS Package for Migration

 - Open Visual Studio.
 - Click on File > New > Project
 - Select Business Intelligence > Integration Services from the left Pane.<br>

 ![SSIS Package](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/ssis_package.png)

 - Create a Data Flow. Add "OLE DB Source" from the left pane (Drag + Drop).<br>

 ![Data Flow](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/dataflow1.png)

 -  Add "ZS MongoDB Destination" from the left pane (Drag + Drop).<br>

 ![Data Flow Destination](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/dataflow2.png)

 - Edit OLE DB Source properties and add source database/table to fetch data.
   - Add a "New" Server.
   - If it is a local server hosted locally on your workstation use Windows Authentication else use SQL Server Authentication for different Accounts.

   ![Add Server](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/1.png)

 ![Add Data Base](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/2.png)

- After we have completed adding the Server, Selecting the database and table from which the data has to be migrated, we can now feed the output to MongoDB destination as follows.



![Feeding Output to Mongo](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/3.png)


- Editing ZS(Zappy's Sys) MongoDB Destination.
  - Add a "New Connection" for MongoDB.<br>
  ![MongoDB Connection](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/4.png)
  - Edit the Connction property Accordingly.<br>
  ![Edit MongoDb Connection](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/5.png)
  - Edit Connection properties. Select newly created MongoDb Connection from drop down.<br>
  ![Add MongoDB](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/6.png)
  - Edit Component properties and add the Mongo Table in which we want to Import the data.<br>
  ![Add Table](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/7.png)
  - Lastly, match/map the Source and Destination Columns.<br>
  ![Map Columns](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/8.png)


## How to migrate Parent-Child data from RDB to MongoDB using ZappySys compents.
 - Contains folowing components:
   - Add Multiple RDBMS Source.
   - Add & Merge Join component for performing JOINS on the RDBMS tables.
   - Add a ZS JSON Generator Transform component for creating a JSON Document from the output of the Merge.
   - Finally, Add a MongoDB Component and Feed the Data to MongoDB Collection.

Layout of the Package.<br>
![SSIS Package](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/ssis_package_new.png)

### Step-by-Step Procedure to follow

1. Create an Integration Services package using Visual Studio Follow **How to create a SSIS Package for Migration**.

2. Do the following under the "Data Flow" tab in the Designer Pane:

    1. Add Parent and Child table Data Source - **OLE DB Source**.<br>
    ![Parent/Child Data Source](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/new1.png)

    2. Right Click to view "Advance Editor" and edit the "Input/output Properties" and make the **IsSorted** field **True** for both Parent and Child.<br>
    ![Edit Property 1](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/new2.png)
    ![Edit Property 2](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/new3.png)

    3. Add a **Merger Join** Component. You can use anytype of joins to get the results.<br>
    ![Merge Join](https://github.com/Gs1TestTeam/MongoDB_Task/blob/master/images/new4.png)

    4. Add a **JSON Generator Transform** component to convert the data into JSON format to later feed it to **MongoDB Destination**.

    5. Finally, Add MongoDB Destination.