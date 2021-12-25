# Data Structure
## BigTable
### table `pets`
- Row key:
  - user-id
- CF:
  - 'owns'
- CQ / Value:
  - pet-id / "name"
### table `feedings`
- Row key:
  - pet-id + `#` + reversed-timestamp
- Column Family:
  - 'feed'
- Column Qualifier / Value:
  - user-id / amount + unit
## MySQL
### table `users`
|Columns|DataType|Not Null|Key|Default|Extra|
|---|---|---|---|---|---|
|email|varchar(100)|v|PRI|
|id|varchar(20)|v|UNI|
|name|varchar(30)|v||
|password|varchar(100)|v|
|joined|timestamp|v||CURRENT_TIMESTAMP|
### table `pets`
|Columns|DataType|Not Null|Key|Default|Extra|
|---|---|---|---|---|---|
|id|varchar(20)|v|PRI|
|name|varchar(30)|v||
|birth|datetime|||
|adopted|datetime|||
|kind|varchar(30)|||