# Data Structure
## BigTable
### feeding
- Row key:
  - pet-id + `#` + reversed-timestamp
- Column Family:
  - 'feed'
- Column Qualifier / Value:
  - user-id / amount
## MySQL
### 'user' table
|Columns|DataType|Not Null|Key|Default|Extra|
|---|---|---|---|---|---|
|email|varchar(100)|v|PRI|
|name|varchar(30)|v||
|password|varchar(100)|v|
|joined|timestamp|v||CURRENT_TIMESTAMP|
### pet