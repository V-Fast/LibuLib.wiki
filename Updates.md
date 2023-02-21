In this page, you will learn how to automatically ask the player to update your mod using [Modrinth](https://modrinth.com).

# Requirements
Here are the requirements:
- A way to register elements only client-side
- Your mod needs to be published, and listed on [Modrinth](https://modrinth.com)
- You need at least one version uploaded on your [Modrinth](https://modrinth.com) project

Once these requirements are good, you can proceed to the next step.

## Queue your mod update
The following **only works client-side**.  
That's what it would look like:

```java
public class SomeRandomClass {
    // The current Modrinth version id
    private static final String versionId = "1.0.0";
    
    public void QueueUpdate() {
        // Check if the mod loaded
        if (FabricLoader.getInstance().isModLoaded("libu")) {
            try {
                // Create an UpdateChecker with the mod name, Modrinth slang, and version id
                UpdateChecker modUpdate = new UpdateChecker(new ModrinthMod("ExampleMod", "examplemod", versionId));
                
                // Request Modrinth your project's latest version
                modUpdate.findLatestVersion();

                // Add your UpdateChecker variable to the queue
                LibuLibClient.addUpdate(modUpdate);
            } catch (IOException e) {
                // If it couldn't send the request
                e.printStackTrace();
            }
        }
    }
}
```

Now, your mod has been added in the update queue!  
Next thing to do is display your the updates.

## Displaying the updates
Once all the mods queued their updates, including Libu itself.  
You will have to display them on the player's screen by doing the following

```java
public class AnotherRandomClass {
    public void display() {
        // You can, very easily, display all the queued updates
        LibuLibClient.displayUpdates();
    }
}
```

Once this is done, you can trigger the method `LibuLibClient.displayUpdates()` and the following screen should appear.

<sub>*The following image uses The Backrooms mod as an example*</sub>
<center><div align="center"><img src="https://cdn-raw.modrinth.com/data/11TCTA08/images/ad9b7a083ff45c51dd5ead0ab82f612287104c81.png" width="700"></div></center>

