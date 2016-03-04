-----> FIND (CURSOR)  /  FIND_ONE (DICT)

| ACTION         | COMMAND                                                     | RESULT|
| ---------------|:-----------------------------------------------------------:| -----:|
| ALL            | db[COL].find() | $1600 |
| WITH QUERY     | db[COL].find(query, projection)      |   $12 |
| NATURAL ORDER  | db[COL].find(query, projection).sort("$natural", ASCENDING)      |    $1 |
| KEY ORDER      | db[COL].find(query, projection).sort("my_key", ASCENDING)      |    $1 |
| LAST 5         | db[COL].find(query, projection).sort("$natural", DESCENDING).limit(5)      |    $1 |
| ONE WITH QUERY | db[COL].find_one(query, projection)      |    $1 |
| LAST ONE       | db[COL].find_one(query, projection).sort("$natural", DESCENDING)      |    $1 |
| TOTAL          | db[COL].find(query).limit(1).count()      |    $1 |
| IF EXISTS      | if db[COL].find(query).limit(1).count() > 0: ...      |    $1 |

* [cur] ALL:            
* [cur] WITH QUERY:     
* [cur] NATURAL ORDER:  
* [cur] KEY ORDER:      
* [cur] LAST 5:         

* [dic] ONE WITH QUERY: 
* [dic] LAST ONE:       

* [int] TOTAL:          
* [bol] IF EXISTS:      
