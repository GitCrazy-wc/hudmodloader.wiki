**Note: This mod does nothing by itself.  It provides utilities for other modders to use.**

**Note: This is not fully released yet.  I plan to have it included in [HUD Mod Loader](https://www.nexusmods.com/fallout76/mods/3144) after the July 22nd update.**

The basic utilities that this mod provides are a mod messaging system, a menu system, and text entry.  Controller support is included for menu navigation and text entry.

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

Create a new instance of SharedHUDTools, providing the name of your mod (needs to be unique, if your mod has multiple parts each needs its own name), and optionally the HUDMode of your mod.  The HUDMode is for the queuing system to work correctly.  If you do not provide the HUDMode, it will default to assuming the mod is always available (i.e. a HUDMenu level mod).

I suggest doing this in a onAddedToStageEvent function.

This step must be done regardless of what other functionality you intend to use.

Example: 

```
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
/* Receiving a message from StatsMeter to StatsMeter_Pipboy */
public function onReceiveMessage(sender:String, msg:String) : void
{
    try
    {
        if(sender == "StatsMeter")
        {
            /* do something with msg */
        }
     }
     catch(e:Error)
     {
     }
}
```

To send a message, call the SendMessage method of the SharedHUDTools instance.  Parameters are the name of the mod that you are sending to and the text to send.  There is an optional third parameter that is a Boolean.  If you do not want the message to be queued, pass `false` as the third parameter.

```
/* Sending a message from StatsMeter_Pipboy to StatsMeter */
this.hudTools.SendMessage("StatsMeter","Hello");
```

## Using Menu System

Example of menu system at work:

![Menu Example](https://ibb.co/1Gj6Lqpq)
![](https://ibb.co/1Gj6Lqpq)

![image 1](/Images/MenuExample.jpg "Image 1")

[[https://github.com/GitCrazy-wc/hudmodloader/blob/main/Images/MenuExample.jpg|alt=Example]]

https://ibb.co/xtNfGKDw

https://ibb.co/1Gj6Lqpq

## Using Text Entry

To perform text Entry, 

Using Menu System


2. Add Shared

