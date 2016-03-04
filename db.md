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

*Use find_one_and_delete(), find_one_and_replace(), find_one_and_update() returns the found document (like find) and then modifies it (use new=True for returning the modified instead of the original). 

| ACTION         | insert one, insert many                                     |RESULT           |
| ---------------|:------------------------------------------------------------| ---------------:|
| ONE  INSERT    | db[COL].insert_one(dictionary)                              | InsertOneResult | 
| MULTI INSERT   | db[COL].insert_many(dictionaries)                           | InsertManyResult| 


| ACTION         | delete one, delete many                                     |RESULT           |
| ---------------|:------------------------------------------------------------| ---------------:|
| ONE  DELETE    | db[COL].delete_one(query)                                   | DeleteResult    | 
| MULTI DELETE   | db[COL].delete_many(query)                                  | DeleteResult    | 




| ACTION         | create_index                                                          |RESULT|
| ---------------|:----------------------------------------------------------------------| ----:|
| SINGLE ASC     | db[COL].create_index("my_key")                                        | None |
| SINGLE DESC    | db[COL].create_index([("my_key", -1)])                                | None |
| DOUBLE MIX     | db[COL].create_index([("my_key1", -1),("my_key2", 1)])                | None |