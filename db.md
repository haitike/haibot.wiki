

| ACTION         | find, find_one                                                       | RESULT|
| ---------------|:---------------------------------------------------------------------| -----:|
| ALL            | db[COL].find()                                                       | cursor|
| WITH QUERY     | db[COL].find(query, projection)                                      | cursor|
| NATURAL ORDER  | db[COL].find(query, projection).sort("$natural", 1)                  | cursor|
| KEY ORDER      | db[COL].find(query, projection).sort("my_key", 1)                    | cursor|
| LAST 5         | db[COL].find(query, projection).sort("$natural", -1).limit(5)        | cursor|
| ONE WITH QUERY | db[COL].find_one(query, projection)                                  | dict  |
| LAST ONE       | db[COL].find_one(query, projection).sort("$natural", -1)             | dict  |
| TOTAL          | db[COL].find(query).count()                                          | int   |
| IF EXISTS ONE  | db[COL].find(query).limit(1).count()                                 | bool  |   


| ACTION         | insert one, insert many                                     |RESULT           |
| ---------------|:------------------------------------------------------------| ---------------:|
| ONE  INSERT    | db[COL].insert_one(dictionary)                              | InsertOneResult | 
| MULTI INSERT   | db[COL].insert_many(dictionaries)                           | InsertManyResult| 

| ACTION         | create_index                                                          |RESULT|
| ---------------|:----------------------------------------------------------------------| ----:|
| SINGLE ASC     | db[COL].create_index("my_key")                                        | None |
| SINGLE DESC    | db[COL].create_index([("my_key", -1)])                                | None |
| DOUBLE MIX     | db[COL].create_index([("my_key1", -1),("my_key2", 1)])                | None |