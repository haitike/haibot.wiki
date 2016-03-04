-----> FIND (CURSOR)  /  FIND_ONE (DICT)

* [cur] ALL:<pre>       </pre>db[COL].find()
* [cur] WITH QUERY:     db[COL].find(query, projection)
* [cur] NATURAL ORDER:  db[COL].find(query, projection).sort("$natural", ASCENDING)
* [cur] KEY ORDER:      db[COL].find(query, projection).sort("my_key", ASCENDING)
* [cur] LAST 5:         db[COL].find(query, projection).sort("$natural", DESCENDING).limit(5)

* [dic] ONE WITH QUERY: db[COL].find_one(query, projection)
* [dic] LAST ONE:       db[COL].find_one(query, projection).sort("$natural", DESCENDING)

* [int] TOTAL:          db[COL].find(query).limit(1).count()
* [bol] IF EXISTS:      if db[COL].find(query).limit(1).count() > 0: ...
