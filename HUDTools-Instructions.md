**Note: This mod does nothing by itself.  It provides utilities for other modders to use.**

**Note: This is not fully released yet.  I plan to have it included in [HUD Mod Loader](https://www.nexusmods.com/fallout76/mods/3144) after the July 22nd update.**

Written by: dtim   
Last updated: 7/20/2025

The basic utilities that this mod provides are a mod messaging system, a menu system, and text entry.  Controller support is included for menu navigation and text entry.

Note that not every part of the Fallout 76 interface is compatible with this mod.  Some .swf files (such as terminalmenu.swf) do not seem to be able to perform the message sending that is needed.  See compatibility section for more.

# End-User Installation

These are the instructions for providing to end-users of your mod.

## When Using [Text Chat](https://www.nexusmods.com/fallout76/mods/151)

1. Edit the file data/configuration/chatmod.ini
1. On the "hudModList=" line, add HUDTools.swf if it is not present, preferably at the beginning of the list.

## When Not Using Text Chat

Requires [HUD Mod Loader](https://www.nexusmods.com/fallout76/mods/3144) 

# Modder Installation

How to add these utilities to your mod.

1. Add HUDTools.swf to you mod's .ba2 pack.  This isn't necessary when using HUD Mod Loader, but will make it easier for end-users who are using Text Chat.

2. Make sure your .swf has the Shared/GlobalFunc, Shared/HUDModes, com.adobe.serialization.json.\*, and Shared.AS3.\* classes (specifically anything needed for BSUIDataManager and UIDataFromClient).  Most of the original Bethesda .swf files have these classes.

3. Add the [SharedHUDTools](https://github.com/GitCrazy-wc/hudmodloader/wiki/SharedHUDTools) class to your mod.

# Using the Tools

Create a new instance of SharedHUDTools, providing the name of your mod (needs to be unique, if your mod has multiple parts each needs its own name), and optionally the HUDMode of your mod.  The HUDMode is for the queuing system to work correctly.  If you do not provide the HUDMode, it will default to assuming the mod is always available (i.e. a HUDMenu level mod).

I suggest doing this in a onAddedToStageEvent function.

Most of the examples below are from a new version of [Simple Stats Meter](https://www.nexusmods.com/fallout76/mods/2082) that is being worked on.

This step must be done regardless of what other functionality you intend to use.

Example: 

```
/* Creating the instance in my pipboy_datapage mod */
this.hudTools = new SharedHUDTools("StatsMeter_Pipboy",HUDModes.PIPBOY);
```

## Sending and Receiving Messages

Register a callback function for receiving messages.  This can be done any time after creating the instance.

```
this.hudTools.Register(this.onReceiveMessage);
```

The callback function has two parameters, one that indicates the name of the mod that sent the messages, and one that gives the message text.  I do recommend putting any code within a callback in a try-catch block.

Example of callback function:

```
/* Receiving a message from StatsMeter (the HUD mod) to StatsMeter_Pipboy (pipboy_datapage) */
public function onReceiveMessage(sender:String, msg:String) : void
{
    try
    {
        if(sender == "StatsMeter")
        {
            /* do something with msg text */
        }
     }
     catch(e:Error)
     {
     }
}
```

To send a message, call the SendMessage method of the SharedHUDTools instance.  Parameters are the name of the mod that you are sending to and the text to send.  The system will queue messages sent to a mod that it does not recognize or thinks is currently unloaded due to HUD mode changes.  The queued messages will be sent once the system receives the Register() command mentioned above.

There is an optional third parameter on SendMessage that is a Boolean.  If you want the message to ignore the queue system, pass `false` as the third parameter.  The message will still attempt to send but will not be queued regardless of mod status.

```
/* Sending a message from StatsMeter_Pipboy to StatsMeter */
/* public function SendMessage(rec:String, msg:String, queue:Boolean = true) : Boolean */
this.hudTools.SendMessage("StatsMeter","Hello");
```

## Using Menu System

Example of menu system at work:

[[https://github.com/GitCrazy-wc/hudmodloader/blob/main/Images/MenuExample.jpg|alt=Menu Example]]

To use the menu system is a multi-step process.

### Activating the menu system.

The first two portions should be done in the part of your mod that will trigger the menu being shown.  This should typically be part of the interface where you can handle input.  For my example, this is done in the pipboy_datapage.swf file.

1. First, define the starting location and direction ("up" or "down") of the menu.  The default direction is "up" as seen in the example picture above.  If the y-coordinate provided is negative, it will be positioned relative to the bottom edge of the screen.  In my code, I call the FormatMenu() just once after creating the instance.

_Note: Colors cannot currently be changed but this will be addressed in a future update to HUDTools.

```
/* public function FormatMenu(x:Number, y:Number, direction:String = "") : Boolean */
this.hudTools.FormatMenu(50,-100);
```

2. At the appropriate time, call the ShowMenu() method.

```
/* This is called from onKeyUp event or ProcessUserEvent method. */
/* public function ShowMenu() : Boolean */
this.hudTools.ShowMenu();
```

### Creating your mod's menu

The next portions should be done in the part of your mod that will actually do something with the menu selections.

3. In the part of the mod that will handle the menu navigation and input, you will need to register two callback functions.  One callback function tells the system what the menu for your mod should look like and the second is to handle when an option is selected.

_Note: The menu system does not currently allow for submenus deeper than one level._

```
this.hudTools.RegisterMenu(this.onBuildMenu,this.onSelectMenu);
```

4. Handle Menu Construction.

The parentItem parameter will have the name of your mod if the system is requesting the root menu.  It will be the identifier of the submenu that you have specified otherwise.

Call AddMenuItem() as appropriate to add options to your menu structure.  There are five parameters.  First, an identifier that should be unique at the mod level (i.e. different mods using the same identifier will **not** cause problems).  Second, the text to show in the menu.  Third, a Boolean indicating if the option is enabled.  Fourth, a Boolean indicating if item is a submenu.  Fifth, a timeout for how often this option can be used.  The default will make the option only usable once until the menu is refreshed (in other words, the mod will complete control when the option is usable again but the menu is only refreshed when the user has navigated the menu again).

```
public function onBuildMenu(parentItem:String = null) : *
{
    /* public function AddMenuItem(id:String, text:String, isEnabled:Boolean = true, isMenu:Boolean = false, timeout:Number = -1) */
    try
    {
        if(parentItem == "StatsMeter")
        {
            this.hudTools.AddMenuItem("A1","Test Entry");
            this.hudTools.AddMenuItem("A2","Test Disabled",false);
            /* Define A3 as a submenu */
            this.hudTools.AddMenuItem("A3","Test Submenu",true,true);
        }
        else if(parentItem == "A3")
        {
            /* Creating A3 submenu */
            this.hudTools.AddMenuItem("B1","Test Entry 2");
            this.hudTools.AddMenuItem("B2","Test Disabled 2",false);
            /* THIS IS AN ERROR, second level submenus are not currently allowed */
            this.hudTools.AddMenuItem("B3","Test Submenu 2",true,true);
            this.hudTools.AddMenuItem("B4","Test Entry 4");
            this.hudTools.AddMenuItem("B5","Test Entry 5");
        }
        else if(parentItem == "B3")
        {
            /* THIS IS AN ERROR, this submenu will never be activated */
            this.hudTools.AddMenuItem("C1","Test Entry 6");
            this.hudTools.AddMenuItem("C2","Test Entry 7");
        }
    }
    catch(e:Error)
    {
    }
}
```

Example of second-level submenu not working:

[[https://github.com/GitCrazy-wc/hudmodloader/blob/main/Images/MenuError.jpg|alt=Menu Error]]

5. Handle Menu Selection

Next, code what to do when an option is selected.  The passed parameter is the unique id of the menu option that was selected.

```
public function onSelectMenu(selectItem:String) : *
{
    if(selectItem == "A1")
    {
        /* perform action A1 */
    }
    else if(selectItem == "B4")
    {
        /* perform action B4 */
    }
}
```

Note: If you plan to start text edit (discussed below) from a menu options, then you need to close the menu first.  This can be done with a call:

```
this.hudTools.CloseMenu();
```

6. Finally, make sure no input will be processed in the onKeyUp or ProcessUserEvent methods.  You can check if the system is currently performing text input or menu input by checking the isActive Boolean.  Different parts of the interface may require checks in other methods.  Pipboy pages, for example, have a CanSwitchTabs and CanSwitchFromCurrentPage methods that should be overridden.

```
if(this.hudTools.isActive)
{
    /* May need to return true or false depending on method. */
    return;
}
```

## Using Text Entry

Example of text entry at work:

[[https://github.com/GitCrazy-wc/hudmodloader/blob/main/Images/SearchExample.jpg|alt=Text Example]]
[[https://github.com/GitCrazy-wc/hudmodloader/blob/main/Images/SearchOSK.jpg|alt=On Screen Keyboard]]

To perform text Entry, there are two primary steps, specifying the format of the entry area and calling the text input method.

The examples below are from a new version of [Map Search](https://www.nexusmods.com/fallout76/mods/2136) that is being worked on.

1. To specify the format of the text input, you need to tell the system the format of the input area itself and also the position of the on-screen keyboard for controller users.  The input area will only be visible during input.  If you want what was typed in to be visible after then you will need to create your own TextField in the same place and toggle the visibility when appropriate.  

Currently, you cannot specify a border for the text input area.  If you want a border, you will need to draw it yourself.  Note that the HUDMenu level where the input area is being drawn is **above** many other interfaces (such as MapMenu, Pipboy pages, etc).  The default colors are the same as what is seen in the example screenshots.

The onscreen keyboard is currently 300 x 180.

```
/* public function FormatTextEdit(x:Number, y:Number, width:Number, height:Number, font:String = "", size:Number = -1, hexColor:String = "", bgHexColor:String = "", bgAlpha:Number = -1) : Boolean */
/* NOTE: MapSearchEntry_tf is the TextField in my code that mirrors the input area */
this.hudTools.FormatTextEdit(MapSearchEntry_tf.x,MapSearchEntry_tf.y,MapSearchEntry_tf.width,MapSearchEntry_tf.height,"$MAIN_Font_Light",20,"ffffff","3d3d3d",0.75);

/* public function FormatOnScreenKeyboard(x:Number, y:Number, hexColor:String = "", bgHexColor:String = "", bgAlpha:Number = -1, selectHexColor:String = "", selectBGHexColor:String = "") : Boolean */
this.hudTools.FormatOnScreenKeyboard(MapSearchEntry_tf.x,MapSearchEntry_tf.y - 200);
```

Screenshot highlighting actual input area:

[[https://github.com/GitCrazy-wc/hudmodloader/blob/main/Images/SearchHighlight.jpg|alt=Text Input Area]]

There is also the option of setting the language of the on-screen keyboard.  Currently, the only options are "en" for English (Latin) and "ru" for Russian (Cyrillic).  If using the input for any searching, I recommend using some normalization to deal with accent marks/diacritics and such.

```
this.hudTools.SetLanguageOnScreenKeyboard("ru");
```

[[https://github.com/GitCrazy-wc/hudmodloader/blob/main/Images/SearchRussian.jpg|alt=Russian Keyboard]]

2. To perform the actual input, you will need to call the TextEdit method, passing a callback function along with an optional starting text.  The entry does not have its own memory, you will need to handle this if you want to continue editing previously entered text.

```
/* public function TextEdit(func:Function, startText:String = "") : Boolean */
this.hudTools.TextEdit(this.onSearchReturn,"not nothing");
```

3. Next, create the callback for the text entry.  The passed parameter gives the text that was entered.  This parameter will be null if the user canceled the input (tab/escape/button B) or if an error occurs.

```
public function onSearchReturn(text:String) : *
{
    if(text != null)
    {
        /* NOTE: MapSearchEntry_tf is the TextField in my code that mirrors the input area */
        this.MapSearchEntry_tf.text = text;
        this.MapSearchEntry_tf.visible = true;
        this.SearchText = MapSearch.NormalizeText(text);
        this.UpdateSearch();
    }
    else
    {
        this.EndSearch();
    }
}
```

4. Finally, make sure no input will be processed in the onKeyUp or ProcessUserEvent methods.  You can check if the system is currently performing text input or menu input by checking the isActive Boolean.  Different parts of the interface may require checks in other methods.  Pipboy pages, for example, have a CanSwitchTabs and CanSwitchFromCurrentPage methods that should be overridden.

```
if(this.hudTools.isActive)
{
    /* May need to return true or false depending on method. */
    return;
}
```

## Error Handling

Many of the methods in SharedHUDTools will return a Boolean indicating a success or failure.

Also, if an error occurs during menu navigation or text entry, the system will stop input and the isActive field will be set to false.

## Compatibility

| SWF File         | Allows Sending   | Allows Receiving |
| ---------------- | ---------------- | ---------------- |
| fishingmenu      | Unknown          | Unknown          |
| hudmenu          | Yes              | Yes              |
| keypadmenu       | Unknown          | Unknown          |
| lockpickingmenu  | No               | Unknown          |
| looksmenu        | Yes              | Yes (assumed)    |
| mapmenu          | Yes              | Yes              |
| newseasonsmenu   | Unknown          | Unknown          |
| perksmenu        | Unknown          | Unknown          |
| pipboymenu       | Yes              | Yes              |
| pipboy_datapage  | Yes              | Yes              |
| pipboy_invpage   | Yes (assumed)    | Yes (assumed)    |
| pipboy_radiopage | Yes (assumed)    | Yes (assumed)    |
| pipboy_statspage | Yes (assumed)    | Yes (assumed)    |
| radialmenu       | Yes              | Yes              |
| vatsmenu         | No               | Yes              |      
| terminalmenu     | No               | Unknown          |
| workshop         | Yes              | Yes              |
