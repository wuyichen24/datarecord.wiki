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

## Query records from databse

## Update existing records into database

## Delete record(s)