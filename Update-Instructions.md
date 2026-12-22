Since the server uses the Cobbleverse modpack with additional mods, the server gets updated when a new official version of Cobbleverse is released. These instructions will guide you through updating your client-side mods via Prism. Any additional mods that are not part of the server must be added on your own; this can be easily done by just adding the mods and their configs directly to your updated instance on Prism.
# How To Update Modpack Via Prism Launcher to Cobbleverse 1.8.1
## Step 1: Allocate More Ram
1. Open Prism Launcher to the homescreen (the place with all of your instances)
2. Click on ‘Settings’ and select the ‘Java‘ tab on the pop-up window
3. Scroll down to the ‘Memory‘ section and make the following adjustments:
   * **Minimum Memory Usage**: 4096 MiB
   * **Maximum Memory Usage**: 10240 MiB
     * If your computer does not have 10 GB of RAM, you can alter the maximum memory usage to either 5376 MiB (6 GB) or 8064 MiB (8 GB); I have not tested running the game at these settings yet so I cannot verify if it can still run or not (I will test it later!)
## Step 2: Update The Modpack On Prism + Replace Modpack Files 
1. Open Prism Launcher to the homescreen
2. Right-click on your previously used Cobbleverse modpack instance and select ‘Edit‘ from the drop-down menu
3. Select the ‘Modrinth‘ tab on the pop-up window
4. Update modpack version to latest one (COBBLEVERSE 1.8.1 for 1.21.1) by clicking ‘Update Pack‘
5. Return to the homescreen, right-click on your updated instance, and select ‘Folder‘
6. Open the ‘minecraft‘ folder to gain access to all of your instance’s files
7. Download the .zip file containing the new mods and their configs
8. Unzip the **Wolfden Cobbleverse 1.8.1** .zip file; there should be 2 folders: ‘mods‘ and ‘config‘
9. Completely **DELETE/REPLACE** all of the files in your 'mods' and 'configs' folder in your instance and ADD the new mods and configs using only **ONE** of these methods:
   1) cutting and pasting BOTH FOLDERS directly into your updated instance’s ‘minecraft‘ folder to replace all of your instance's files
   2) deleting your instance’s ‘mod‘ and ‘config‘ folder before cutting and pasting BOTH FOLDERS folders into your modded instance’s ‘minecraft‘ folder
   3) deleting ALL of the files in your instance’s ‘mod‘ and ‘config‘ folder, then transferring ALL of the files from the .zip file into those empty folders (MAKE SURE YOU PUT THEM IN THE RIGHT PLACE)
10. Verify that your game is functional by launching your instance via Prism Launcher; if you can load in, you can join the server!
11. It is recommended to modify/adjust your shaders and resource packs and keybinds if needed BEFORE you load into the game, since it takes a while for your client to process those changes; you might have to manually close your instance if your game takes a long time to load. 
12. If you join the server and press 'E' to open your inventory, your screen will freeze for a few seconds before your inventory and REI menu open up. This is normal and only occurs because of how many new blocks I've added to the game ^_^ After the first time you open your inventory, it shouldn't freeze anymore since all of the blocks have been loaded.
## REI Mod Error When Left-Clicking Items to View Recipes
If you're attempting to view an item's recipe on the REI menu by left-clicking it and you receive an error in chat that says "Operator permissions are required to cheat items", that just means you need to DISABLE cheats in the REI menu:
1. Press "E" to open up your inventory alongside your REI menu
2. Hover over the gear icon right next to the REI search bar
3. Click on the "Cheating" button to disable it
4. Now you should be able to view recipes by left-clicking!
## Recommended Keybinds
Since I added multiple new mods, there are going to be several keybind conflicts that you can unbind yourself by clicking on the keybind and pressing the 'Esc' key. Additionally, you can replace specific ones with an alternative keybind. I've listed recommendations below:
* Pat Entity: Shift + Left Click
* Open Config Screen: Not Bound
* Toggle Belt Lantern: Not Bound
* Toggle Debug Gizmos: Not Bound
* Open GEODE Settings: Not Bound
* Party Shift Down: Not Bound
* Party Shift Up: Not Bound

_Note: If certain mods need to be changed to a specific version, you can change it by clicking on the "Mods" tab, right-clicking the mod in question, and select "Change Version"_
