-----> FIND (CURSOR)  /  FIND_ONE (DICT)

| ACTION         | COMMAND                                                              | RESULT|
| ---------------|:--------------------------------------------------------------------:| -----:|
| ALL            | db[COL].find()                                                       | cursor|
| WITH QUERY     | db[COL].find(query, projection)                                      | cursor|
| NATURAL ORDER  | db[COL].find(query, projection).sort("$natural", ASCENDING)          | cursor|
| KEY ORDER      | db[COL].find(query, projection).sort("my_key", ASCENDING)            | cursor|
| LAST 5         | db[COL].find(query, projection).sort("$natural", DESCENDING).limit(5)| cursor|
| ONE WITH QUERY | db[COL].find_one(query, projection)                                  | dict  |
| LAST ONE       | db[COL].find_one(query, projection).sort("$natural", DESCENDING)     | dict  |
| TOTAL          | db[COL].find(query).limit(1).count()                                 | bool  |
| IF EXISTS      | if db[COL].find(query).limit(1).count() > 0: ...                     | int   |   
