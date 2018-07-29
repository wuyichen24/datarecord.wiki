### Supported Database Systems
Currently, there are 3 supported database systems for DataRecord:
- MySQL
- PostgreSQL
- Oracle

More details for connections:

| Database | Driver Class | Default Protocol | Default Port Number |
| -- | -- | -- | -- |
| MySQL | com.mysql.jdbc.Driver | mysql | 3306 |
| PostgreSQL | org.postgresql.Driver | postgresql | 5432 |
| Oracle | oracle.jdbc.driver.OracleDriver | oracle:thin:@ | 1521 |

### Table
For any new tables, you need to add "RecordId" column as the default column, this column will be used to identify different records
- Column name: RecordId
- Column type: bigint(20)
- Set this column as primary key
- You can use this template to create a new table:
```sql
CREATE TABLE `table name` (
    `RecordId` bigint(20) NOT NULL AUTO_INCREMENT,
    // add other columns
    PRIMARY KEY (`RecordId`)
) ENGINE=InnoDB AUTO_INCREMENT=18 DEFAULT CHARSET=latin1;
```

### The mapping between The column type in table and the field type in Java class 
| Column Type in DB | Field Type in Java | 
|-|-|
| VARCHAR | String | 
| INT | Integer |
| BIGINT | Long |
| DOUBLE | Double |

Currently, Date is not supported in the current version. It will be available in the next release.