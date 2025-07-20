**Note: This mod does nothing by itself.  It provides utilities for other modders to use.**

**Note: This is not fully released yet.  I plan to have it included in [HUD Mod Loader](https://www.nexusmods.com/fallout76/mods/3144) after the July 22nd update.**

The basic utilities that this mod provides are a mod messaging system, text entry, and a menu system.  Controller support is included for the text entry and menu navigation.

# End-User Installation

These are the instructions for providing to end-users of your mod.

## When Using [Text Chat](https://www.nexusmods.com/fallout76/mods/151)

Edit the file data/configuration/chatmod.ini
On the "hudModList=" line, add HUDTools.swf if it is not present, preferably at the beginning of the list.

## When Not Using Text Chat

Requires [HUD Mod Loader](https://www.nexusmods.com/fallout76/mods/3144) 

# Modder Installation

How to add these utilities to your mod.

1. Add HUDTools.swf to you mod's .ba2 pack.  This isn't necessary when using HUD Mod Loader, but will make it easier for end-users who are using Text Chat.

2. Make sure your .swf has the Shared/GlobalFunc, Shared/HUDModes, com.adobe.serialization.json.*, and Shared.AS3.* classes (specifically anything needed for BSUIDataManager and UIDataFromClient).  Most of the original Bethesda .swf files have these classes.

3. Add the SharedHUDTools class to your mod.

# Using the Tools



2. Add Shared

