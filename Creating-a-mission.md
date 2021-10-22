This is a guide on how to greate a mission for Generally Dangerous. 
It is important to realise that as a mission maker, and especially as a Zeus, that you are directly responsible for the enjoyment of other players. Please keep this in mind while creating your missions; the main priority should always be to create an enjoyable mission for our players.

We try to rely as little as possible on the actual mission for non mission-specific systems. This means we can replay older missions with updated frameworks. This means the framework is only responsible for a couple things: 
 - Setting mission attributes, such as name and author. 
 - Making sure we have a consistent naming convention. 
 - Making sure we have a consistent briefing. 
 - Set up mission file for using CBA Macros. 

These are all things that work well on their own, and it doesn't matter much if these aren't updated. However, it will always be good to have a backup of you mission somewhere, in case we change something about the framework. 

## General notes
* We try to keep our missions fairly short. Try to aim for 45 to 90 minutes. This allows us to do multiple missions per game night. 
* We replay our missions. You could take this into account by adding some randomness to things. 

## Getting started 
1. [Download](https://github.com/Jaccodouma/GDMF-A3/archive/refs/heads/main.zip) the framework and copy it over to your mission folder. You can ignore the `.gitattributes` and `.gitignore` files. 
1. Create your mission! Place down enemies, friendlies, vehicles etc. Change your units' gear and set up any scripts your mission needs. 
    * We have a script that deletes all items in a unit's inventory and replaces it with our recommended ACE Medical items. Keep in mind that this may remove some things such as explosives clackers etc. To use it, press `ctrl + D`, paste `call compile preprocessFileLineNumbers "scripts\set3DENGear.sqf";` and execute.
    * Try to make heavy use of randomization to aid replayability. You can give waypoints a random area. Also using LAMBS or FEN makes populating the area a lot simpler. My personal favourites are "Task Camp", "Task Garrison" and "Task Patrol" in "LAMBS Danger Waypoints".
1. Change the decription.ext to fit your mission. Don't change anything below the `loadscreen` line. 
1. Change the briefing.sqf to fit your mission. Don't touch anything below the `_notes` string. 
1. Change the picture.jpg file into something fitting your mission. There's a template.png included in the framework. Make sure to delete this file after! We generally use a screenshot of the environment the mission is in. 

## Gear
Gear wise, we recommend the following. This is in addition to the weapons and mission specific gear you give the players, and is mainly medical supplies. 

### **Rifleman**
A rifleman should roughly have these supplies. 
| Amount | Name | Classname |
| --- | --- | --- |
| 20x | Bandage (basic) | `ACE_fieldDressing` |
| 4x | Morphine Autoinjector | `ACE_morphine` |
| 2x | Tourniquet (CAT) | `ACE_tourniquet` |
| 2x | Blood IV (250ml) | `ACE_bloodIV_250` |
| 1x | Splint | `ACE_splint` |

You can also decide to give (some) units an Entrenching Tool (`ACE_EntrenchingTool`). 

### **Medic**
A medic should have roughly these supplies in addition to the regular supplies.
| Amount | Name | Classname |
| --- | --- | --- |
| 60x | Bandage (basic) | `ACE_fieldDressing` |
| 10x | Morphine Autoinjector | `ACE_morphine` |
| 20x | Epinephrine Autoinjector | `ACE_epinephrine` |
| 4x | Blood IV (1000ml) | `ACE_bloodIV_1000` |
| 6x | Blood IV (500ml) | `ACE_bloodIV_500` |
| 8x | Blood IV (250ml) | `ACE_bloodIV_250` |
| 8x | Tourniquet (CAT) | `ACE_tourniquet` |
| 8x | Splint | `ACE_splint` |

# Radios
[This page](https://acre2.idi-systems.com/wiki/user/basic-concepts) shows radios and their ranges. Our framework now includes a script that automatically adds specific radios to specific units. You can change this in `init.sqf`, but the defaults should suffice. 

# My process (roughly)
1. I select a map, and start to look around for a fun idea/region. When I settle on a region I select it using the "Cover Map" module. 
1. I create a rough outline of the mission using map markers (where we start, where the objectives are) 
1. Come up with what forces we'll be playing as and against. 
1. Start creating the objectives and populating the area with enemies. 
1. Create other special things (reinforcements, scripts etc)
1. Create friendlies and set their gear
1. Create the trigger for the ending.
1. Finish up by adding the briefing etc. 