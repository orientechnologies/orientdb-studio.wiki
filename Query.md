# Execute a query

Studio supports auto recognization of the language you're using: between those supported: [SQL](https://github.com/orientechnologies/orientdb/wiki/SQL) and [Gremlin](https://github.com/orientechnologies/orientdb/wiki/Gremlin). While writing, use the auto-complete feature by pressing CTRL + SPACE.

To execute the query, press the **Run** button or use the keyboard by pressing the CTRL + ENTER keys.

![Query result](images/browse.png)

By clicking the @rid value in the result set, you will go into [document edit](Edit Document) mode if the record is a Document, otherwise you will go into [vertex edit](Edit Vertex).

## Look at the JSON output

Studio speaks with OrientDB Server using [HTTP/RESt+JSON protocol](https://github.com/orientechnologies/orientdb/wiki/OrientDB-REST). To see the output in JSON format, press the **RAW** tab.

![Query result](images/resultRaw.png)
