# Updates
In this page, you will learn how to automatically ask the player to update your mod using [Modrinth](https://modrinth.com).

Here are the requirements:
- A way to register elements only client-side
- Your mod needs to be published, and listed on [Modrinth](https://modrinth.com)
- You need at least one version uploaded on your [Modrinth](https://modrinth.com) project

Once these requirements are good, you can proceed to the next step.

## Queue your mod update
The following **only works client-side** and also **only works while booting up the game**.  
That's what it would look like:

```java
public class ClientInitializer implements ClientModInitializer {
    // The current Modrinth versionId
    private static final String versionId = "1.0.0";
    
    @Override
    public void onInitializeClient() {
        // check if the mod loaded
        if (FabricLoader.getInstance().isModLoaded("libu")) {
            try {
                // Create an UpdateChecker with the mod name, Modrinth slang, and versionId
                UpdateChecker modUpdate = new UpdateChecker(new ModrinthMod("ExampleMod", "examplemod", versionId));
                
                // Request Modrinth your project's latest version
                modUpdate.findLatestVersion();

                // Add your UpdateChecker variable to the queue
                LibuLib.addUpdate(modUpdate);
            } catch (IOException e) {
                // If it couldn't send the request
                e.printStackTrace();
            }
        }
    }
}
```

Now, let's imagine you have not updated [The Backrooms](https://modrinth.com/mod/backrooms) Mod in a while.
You boot up the game and you will be greeted with this:
<center><div align="center"><img src="https://cdn-raw.modrinth.com/data/11TCTA08/images/ad9b7a083ff45c51dd5ead0ab82f612287104c81.png" width="700"></div></center>

