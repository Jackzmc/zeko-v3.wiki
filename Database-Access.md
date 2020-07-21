Zeko also comes with support to connect with a rethinkdb database.

WIP: Currently src/Database.js has a constructor of (client, logger) and returns direct rethinkdbdash pool (r)

## Extra Information

### DataManager
DataManager has a static field:
```js
getDataDirectory(subDirName, autoCreate);
```
This can be used to get a subfolder or the root data folder to store any misc files.