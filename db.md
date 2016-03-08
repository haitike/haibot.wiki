| ACTION         | find, find_one                                                       | RESULT|
| ---------------|:---------------------------------------------------------------------| -----:|
| ALL            | db[COL].find()                                                       | cursor|
| WITH QUERY     | db[COL].find(query, projection)                                      | cursor|
| NATURAL ORDER  | db[COL].find(query, projection).sort("$natural", 1)                  | cursor|
| KEY ORDER      | db[COL].find(query, projection).sort("my_key", 1)                    | cursor|
| LAST 5         | db[COL].find(query, projection).sort("$natural", -1).limit(5)        | cursor|
| LAST ONE       | db[COL].find_one(query, projection).sort("$natural", -1)             | dict  | 
| ONE WITH QUERY | db[COL].find_one(query, projection)                                  | dict  |
| DELETE AFTER   | db[COL].find_one_and_delete(query, projection)                       | dict  | 
| REPLACE AFTER  | db[COL].find_one_and_replace(query, projection)                      | dict  | 
| UPDATE AFTER   | db[COL].find_one_and_update(query, projection)                       | dict  | 
| TOTAL          | db[COL].find(query).count()                                          | int   |
| IF EXISTS ONE  | db[COL].find(query).limit(1).count()                                 | bool  | 

* Example: db[COL].find({"a":1},{"a":True, "b":True})


| ACTION         | insert one, insert many                                     |RESULT           |
| ---------------|:------------------------------------------------------------| ---------------:|
| ONE  INSERT    | db[COL].insert_one(document)                               | InsertOneResult | 
| MULTI INSERT   | db[COL].insert_many(documents)                              | InsertManyResult| 


| ACTION         | delete one, delete many                                     |RESULT           |
| ---------------|:------------------------------------------------------------| ---------------:|
| ONE  DELETE    | db[COL].delete_one(query)                                   | DeleteResult    | 
| MULTI DELETE   | db[COL].delete_many(query)                                  | DeleteResult    | 


| ACTION             | update_one, update_many_replace_one                          |RESULT           |
| -------------------|:-------------------------------------------------------------| ---------------:|
| REPLACE            | db[COL].replace_one(query, document)                         | UpdateResult    | 
| REPLACE + UPSERT   | db[COL].replace_one(query, document, upsert=True)            | UpdateResult    |
| UPDATE MANY        | db[COL].update_many(query,{"$set": update_dict})             | UpdateResult    | 
| UPDATE ONE         | db[COL].update_one(query,{"$set": update_dict})              | UpdateResult    | 
| UPDATE ONE+UPSERT  | db[COL].update_one(query,{"$set": update_dict},upsert=True)  | UpdateResult    |
| UPDATE ONE+PUSH    | db[COL].update_one(query,{"$push": update_dict})             | UpdateResult    |
| UPDATE ONE+PULL    | db[COL].update_one(query,{"$pull": update_dict})             | UpdateResult    |
| UPDATE ONE+ADDTOSET| db[COL].update_one(query,{"$addToSet": update_dict})         | UpdateResult    |

* Example: db[COL].replace_one({"a":1},{"c":3}, upsert=True)

| ACTION         | create_index                                                              |RESULT|
| ---------------|:--------------------------------------------------------------------------| ----:|
| SINGLE ASC     | db[COL].create_index("my_key")                                            | None |
| SINGLE DESC    | db[COL].create_index([("my_key", -1)])                                    | None |
| DOUBLE MIX     | db[COL].create_index([("my_key1", -1),("my_key2", 1)])                    | None |
| DOUBLE MIX     | db[COL].create_index([("my_key1", -1),("my_key2", 1)],,name="entry_index")| None |

| ACTION         | others                                                                |
| ---------------|:----------------------------------------------------------------------|
| executionStats | db[COL_ENTRIES].find().explain()["executionStats"]                    |
| force index    | db[COL_ENTRIES].find().hint("index name")                             |
| force index    | db[COL_ENTRIES].find().hint([("my_key", -1)])                         |
| force index    | db[COL_ENTRIES].find().hint([("my_key1", -1),("my_key2", 1)])         |

* Look what key is used in execution:  db[COL_ENTRIES].find().explain()["executionStats"]["executionStages"]["inputStage"]["indexName"]