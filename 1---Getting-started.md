# Getting started
Follow these steps to get DebugGhost up and running in your project:
* [include the lib in your project](#include-the-lib-in-your-project) (for debug build-type or a certain product-flavour)
    * [as lib with jitpack.io](#add-lib-with-jitpack.io) (no maven repo yet, sry)
    * [as module in your project](#add-lib-as-module-in-your-project)
* [setup Application class](#setup-application-class)
    * [include DebugGhostBridge](#include-Debugghostbridge)

## Include the lib in your project
### Add lib with jitpack.io
Add jitpack.io as maven repository to your projects build.gradle
```gradle
...
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
        ...
    }
}
...
```
Add the following line to your apps build.gradle (v1.0 is the tag, you can also use the commit hash)
```gradle
dependencies {
  ...
  // only compile for debug build-type
  debugCompile 'com.github.sanidgmbh:debugghost:v1.0'
  
  // alternatively only for product flavours
  // <productFlavourName>Compile 'com.github.sanidgmbh:debugghost:v1.0'
}
```

### Add lib as module in your project
* Checkout/download DebugGhost.
* in AndroidStudio: File > New > Import Module...
* select the location of your DebugGhost download
* name the module :debugghostlib (or whatever you like, just make sure the name matches in the dependencies section later)
* add the following line to your apps build.gradle
```gradle
dependencies {
  ...
  // only compile for debug build-type
  debugCompile project(path: ':debugghostlib')
  
  // alternatively only for product flavours
  // <productFlavourName>Compile project(path: ':debugghostlib')
}
```
### Setup Application class
In order to only compile DebugGhostLib in certain build-types or product-flavours we need an abstract Application class which will be derived in the special flavours. Put the following class in your `main` folder (under `java` > `your.app.package`):
```java
public class AbstractDebugGhostExampleApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        // Do your general application stuff
    }
}
```
Now, for your release build type (or product flavour), you add the following Application class to your `release` (or product-flavour) folder (also under `java` > `your.app.package`):
```java
public class MyApp extends AbstractDebugGhostExampleApplication {
    @Override
    public void onCreate() {
        super.onCreate();
    }
}
```
This is the application class that will **not** reference DebugGhostLib.

Also tell your `AndroidManifest.xml`that you're using your own application class; this will be done in your `main` folder:
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest package="demo.app.android.sanid.com.debugghostexample" xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- permissions go here -->
    <application android:name=".MyApp"> <!-- register your own application class -->
        <!-- your activities go here -->
    </application>
</manifest>
```
Now, for your debug build type (or product flavour), you add the following Application class to your `debug` (or product-flavour) folder (also under `java` > `your.app.package`):
```java
public class MyApp extends AbstractDebugGhostExampleApplication {
    private DebugGhostBridge mDebugGhostBridge;

    @Override
    public void onCreate() {
        super.onCreate();

        mDebugGhostBridge = new DebugGhostBridge(this, MyDatabaseHelper.DATABASE_NAME, MyDatabaseHelper.DATABASE_VERSION);
        mDebugGhostBridge.startDebugGhost();
    }
}
```
In this Application class we reference the DebugGhostBridge and also start it.

[No SQLite Database?](./2---configuration#using-debugghost-without-sqlite-database)

#### Include DebugGhostBridge
In the debug package (or whatever product-flavour you chose) I usually create a debugghost-package to seperate this part (`your.app.package.debugghost`) and add the DebugGhostBridge (referenced in our Application class) to it. It looks like this:
```java
public class DebugGhostBridge extends AbstractDebugGhostBridge {
    public DebugGhostBridge(Context context, String databaseName, int databaseVersion) {
        super(context, databaseName, databaseVersion);
        initCommands();
    }

    private void initCommands() {
        // add your custom commands here which are derived from AbstractGhostCommand
        // e.g. 
        // addGhostCommand(new ShowToastCommand(mContext, "Show toast in app", "show_toast", " "));
    }
}
```
[Using GhostCommands](./2---Configuration#using-ghostcommands)

Your project tree now looks something like this:

![project tree](https://github.com/sanidgmbh/debugghost/blob/master/wiki/screenshot_debugghost_project-tree.png)

## Browsing SQLite database and getting device info
Without doing anything more you can start your app and the DebugGhostService (depending on your build-type or product-flavour configuration) will start. In the notification bar the service tells you on which IP and port (default is 8080) it is running.
Connect to the device in **the same local network** via your browser on the development machine.
```bash
http://<my-ip>:8080
```

***

[Next: Configuration >](../2---Configuration)