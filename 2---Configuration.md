# Configuration

* [Using DebugGhost without SQLite database](#using-debugghost-without-sqlite-database)
* [Using GhostCommands](#using-ghostcommands)

## Using DebugGhost without SQLite database
It's not required to add a database name and version. Just pass `null` for the name and `-1` for the version to the constructor of the DebugGhostBridge.
```java
...
mDebugGhostBridge = new DebugGhostBridge(this, null, -1);
mDebugGhostBridge.startDebugGhost();
...
```

## Using GhostCommands
´// TODO´