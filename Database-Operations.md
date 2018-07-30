## Build and close connection
### Build connection
You need to create a new GenericDbConfig object which contains all the database connection info (host, port, database name, username and password). And then pass this object into DataRecordManager.buildConnection().
```java
GenericDbConfig config = new GenericDbConfig("localhost", "3306", "test", "root", "abcd1234");
DataRecordManager.buildConnection(DbType.MYSQL, config);
```
For the first parameter of DataRecordManager.buildConnection(). you can specify the type of the database. Currently it supports MySQL, PostgreSQL and Oracle database. DbType is a enumeration type and you can use it like:
```java
DbType.MYSQL        // build connection to MySQL
DbType.POSTGRESQL   // build connection to PostgreSQL
DbType.ORACLE       // build connection to Oracle
```

### Close connection
Just call this line:
```java
DataRecordManager.closeConnection();
```

## Create and insert new record(s) into database
### Create a new record
For create a new record, you need to call DataRecordManager.addDataRecord():
```java
DataRecord record = DataRecordManager.addDataRecord("table_name");
```
The parameter for this function is the name of the table which this record needs to map to.
This function will add this new record into the commit pool, but not insert into database directly. Next time when you call DataRecordManager.storeAndCommit(), this new record will be stored into database.

### Populate values in to a record
After creating the new record, you can populate different values into different columns, like:
```java
record.setDataField("column_name", value);
```
The first parameter is the column name, the second parameter is the value you want to populate into that column.
This function call will use function overload concept to accept different types of value into different columns, so the function call will look same when you populate different types of values. Also it will check the type of the value populate into the field with the type of the column in the database when you commit your record.

### Insert record(s) from memory into database
After you finished creating records and you want to insert them into database. You just need to call:
```java
DataRecordManager.storeAndCommit();
```
This function will also save the change of existing records into database too.

## Query record(s) from database
### Query records
For querying records from database, you can make a call like:
```java
String whereClause = "name = 'Amy'";
List<DataRecord> studentList = DataRecordManager.queryDataRecords("Student", whereClause);
```
The first parameter of the function queryDataRecords() is the table you want to query, the second parameter is the where clause.
If there is no result for your query, the function will return a empty list rather than a null value.
If there has some records for your query, all the records in the list will be returned and also stored into the commit pool.

### Read values from records
You can read values from the records you queried, like:
```java
record.getStringVal("column_name");   // get string value
record.getDoubleVal("column_name");   // get double value
record.getIntegerVal("column_name");  // get integer value
record.getLongVal("column_name");     // get long value
```
For getting values from records, you need to make similar function call based on the type of the column. If you try to get the value from the column which is not exisitng in the table or the function call you make can not match the type of the column you read, it will throw an exception.

## Update existing record(s) into database
After querying records from database, not only you can read values, but also you can update those existing records. You can use same function call to modified the value in any field like:
```java
record.setDataField("column_name", value);
```
After you finish all the changes on existing records, you can call
```java
DataRecordManager.storeAndCommit();
```
to save the changes into database.

## Delete record(s)
This functionality is not available in the current version, needs to be implemented in next release.