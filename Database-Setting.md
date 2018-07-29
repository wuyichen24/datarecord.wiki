### Supported Database Systems
Currently, there are 3 supported database systems for DataRecord:
- MySQL
- PostgreSQL
- Oracle

### Table
For any new tables, you need to add "RecordId" column as the default column, this column will be used to identify different records
- Column name: RecordId
- Column type: 
------

- For any new tables , you need to  “RecordId” column, this column will be used to identify different records
    - Column name: “Record”
    - Column type: bigint(20)
    - Set this column as primary key
    - Use this template to create
		CREATE TABLE `table name` (
  			`RecordId` bigint(20) NOT NULL AUTO_INCREMENT,
  			// add other columns
        			PRIMARY KEY (`RecordId`)
	) ENGINE=InnoDB AUTO_INCREMENT=18 DEFAULT CHARSET=latin1;
- The mapping between The column type in table and the field type 
	 VARCHAR => String
	 INT => Integer
	 BIGINT => Long
	 DOUBLE => Double