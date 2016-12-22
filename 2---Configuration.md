# Configuration

* [Using DebugGhost without SQLite database](#using-debugghost-without-sqlite-database)
* [Using GhostCommands](#using-ghostcommands)
    * [Send custom values](#send-custom-values)

## Using DebugGhost without SQLite database
It's not required to add a database name and version. Just pass `null` for the name and `-1` for the version to the constructor of the DebugGhostBridge.
```java
...
mDebugGhostBridge = new DebugGhostBridge(this, null, -1);
mDebugGhostBridge.startDebugGhost();
...
```

## Using GhostCommands
GhostCommands execute code in your app with just clicking on the button in your browser. 

To create a command, your class must conform to the GhostCommand-Interface. You can also just extend the AbstractGhostCommand class. For a demo, you can copy the following class:
```java
public class GhostToastCommand extends AbstractGhostCommand {
    
    public GhostToastCommand(Context context, String label, String key, String value) {
        super(context, label, key, value);
    }

    @Override
    public void execute(String value) {
        Toast.makeText(mContext, "GhostToastCommand: " + value, Toast.LENGTH_SHORT).show();
    }
}
```
In the DebugGhostBridge, add the command to the list:
```java
public class DebugGhostBridge extends AbstractDebugGhostBridge {

    public DebugGhostBridge(Context context, String databaseName, int databaseVersion) {
        super(context, databaseName, databaseVersion);
        initCommands();
    }
    
    private void initCommands() {
        addGhostCommand(new GhostToastCommand(mContext, "Send scary toast", "scary_toast", "Buhuu"));
    }
}
```
### Send custom values
If your leave the value-field empty or write down some string, this value will be fix and under the Command section you will only find a button.

Using `[]` you will get a button with a text field and you can enter whatever value you like in the browser.

For a default value, just write it in the placeholders:

`[my default-value]`

```java
...
  addGhostCommand(new GhostToastCommand(mContext, "Send scary toast", "scary_toast", "[my default-value]"));
...
```
Commands with and without text fields are seperated in the browser window:
![command windows](https://github.com/sanidgmbh/debugghost/blob/master/wiki/screenshot_debugghost_commands.png)

#### Restrictions
* Whitespaces are not allowed in the command-key. Use snake-case (`scary_toast`)
* You can not use the tilde (`~`) in any of the command fields (name, key, value). It's is a reserved character for GhostCommands.