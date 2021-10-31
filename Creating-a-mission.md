This is a guide on how to greate a mission for Generally Dangerous. 

Some aspects of this guide are mandatory- that is to say a minimum for a mission to work.
Other sections are either reccomendations or aspects of mission making that we strongly encourage.

It is important to realise that as a mission maker, you are directly responsible for the enjoyment of other players and the smooth running of a gamenight. Keep this in mind while creating your missions; the main priority is always to make an enjoyable mission for our members.

We try to rely as little as possible on the actual mission for non mission-specific systems. This means we can replay older missions with updated frameworks. This means the framework is only responsible for a couple things: 
 - Setting mission attributes, such as name and author. 
 - Making sure we have a consistent naming convention. 
 - Making sure we have a consistent briefing. 
 - Set up mission file for using CBA Macros. 

These are all things that work well on their own, and it doesn't matter much if these aren't updated. However, it will always be good to have a backup of you mission somewhere, in case we change something about the framework.

# General notes
* We try to keep our missions fairly short. Try to aim for 45 to 90 minutes. This allows us to do multiple missions per game night. 
* We replay our missions. You could take this into account by adding some element of randomness to your missions (i.e. chance of enemies spawning in different areas).
* We don't use the virtual arsenal or any other form of loadout selection. Players spawn with the loadouts you have assigned them.
* Teamwork, a mature atmosphere, and enjoyment is what we strive for. Always think about this when going about designing a mission.
* Historical authenticity is not the be all or end all.
* MOST of our missions are 1 life only. At the very least, players should not be able to teleport after dying.
* Finally, each and every new mission MUST be tested on the server before it goes live as a playable mission.

# Using the framework
1. [Download](https://github.com/Jaccodouma/GDMF-A3/archive/refs/heads/main.zip) the framework and copy it over to your mission folder. You can ignore the `.gitattributes` and `.gitignore` files. 
1. Create your mission! Place down enemies, friendlies, vehicles etc. Change your units' gear and set up any scripts your mission needs. 
    * We have a script that deletes all items in a unit's inventory and replaces it with our recommended ACE Medical items. Keep in mind that this may remove some things such as explosives clackers etc. To use it, press `ctrl + D`, paste `call compile preprocessFileLineNumbers "scripts\set3DENGear.sqf";` and execute.
1. Change the decription.ext to fit your mission. Don't change anything below the `loadscreen` line. 
1. Change the briefing.sqf to fit your mission. Don't touch anything below the `_notes` string. 
1. Change the picture.jpg file into something fitting your mission. There's a template.png included in the framework. Make sure to delete this file after! We generally use a screenshot of the environment the mission is in.

# Mission maker role
Since mission making is a very important job, you'll need to do a few things before becoming a regular mission maker.
1. Read this guide.
1. Speak to a staff member and confirm that you've read and agree with these guidelines. From there you'll be given further advice and accepted as a probationary mission maker.
1. Create your first mission
1. Meet again with a staff member to go through the details of your mission. We'll also test it on the server.
1. Following the first live playthrough of your mission, you'll be granted full mission maker status.

We've added this role to ensure that all mission makers agree to the same set of principles when making missions. In doing so, we aim to ensure that our standards remain high.

# Mandatory gear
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

# **Loadouts**
Firstly, we do not use the arsenal or any form of selecting weapons. Players use what they spawn with- all in the interest of balance and teamplay.

When it comes to loadouts, historical authenticity is encouraged in order to create a specific theme or setting for a mission.

With that said, it is absolutely not the most important aspect of good mission making and can be a source of problems if done poorly.

The way you set up loadouts has a big impact on how a mission flows and how players work in teams. For exmaple, if everyone had access to binoculars and powerful optics, this would make long range engagements too easy- meaning there would be less focus on tactics and movement.

Therefore, where possible we encourage the following:
1. The use of shorter range optics for most roles besides marksman or squad leader for example
2. Having mutually supportive roles (i.e. Assitant gunners/AT or spotters)
3. Generally considering how the loadouts in your mission will affect gameplay. Too much AT makes armoured threats less of a problem for example.

# Radios
[This page](https://acre2.idi-systems.com/wiki/user/basic-concepts) shows radios and their ranges. Our framework now includes a script that automatically adds specific radios to specific units. You can change this in `init.sqf`, but the defaults should suffice.

# Support and assets
In 99% of cases, support assets such as aircraft or tanks are just that- support. Their role is to support and complement infantry as this encourages the greatest level of teamwork and ensures a mission is more balanced.

Think about the following:
1. Does this particular asset really work with the type of mission I'm making?
1. How much does this support change the balance of power? Will it make things too easy or too complicated?
1. How many different ways could this asset be used by a commander? Have I thought too narrowly about how it may be used?

For the time being, we heavily encourage keeping the use of armour and air support to a minimum.

# Mission setting and theme
Historical authenticity and a unique theme for your mission is encouraged as this greatly improves immersion and overall enjoyment. There are some pitfalls that should be avoided however.

It's very important that you avoid making your mission too restrictive (i.e. Forcing the group to approach a mission a particular way becuase it represents a historical event).

We are not a re-enactment group. An authentic theme and setting is good but you should avoid making your missions too linear. Remember that we aim for replayability and therefore multiple ways of completing a mission is a bonus!

Make sure to put a lot of thought into exactly where your mission will be taking place. Pick your map and location then take some time to survey the area in the editor to pick out locations and identify locations/terrain features that players are likely to use and design your mission around this. Work with the map, not against it!

Think about which map will best suit your mission. Alternatively, do the same process but backwards.

# Respawning and death
Most of our missions are 1 life only missions. This is because it offers a serious consequence for dying which makes teamwork and planning much more important.

If you wish to include respawning in your operation. You should avoid giving players the option to teleport to their group. Have a logistics vehicle or heli for transporting players for example.

# A rough mission making process
1. I select a map, and start to look around for a fun idea/region. When I settle on a region I select it using the "Cover Map" module. 
1. I create a rough outline of the mission using map markers (where we start, where the objectives are) 
1. Come up with what forces we'll be playing as and against. 
1. Start creating the objectives and populating the area with enemies. 
1. Create other special things (reinforcements, scripts etc)
1. Create friendlies and set their gear/loadouts
1. Create the trigger for the ending.
1. Finish up by adding the briefing etc. 

# Final notes
It's worth remembering once again that the absolute priority is making a mission that strongly encourages teamwork and is enjoyable for everyone.

Creating a mission requires a lot of thought into exactly how we would go about playing it on any given gamenight. Take your time and plan things out.

Ask yourself:
Are there multiple ways this mission can be completed?
Is the mission balanced? Or is too hard, too easy?
What is everyone's role? Will everyone be fully involved?
Does this mission encourage teamwork?
Is my mission too complicated or challenging for a small group?
Can it be completed in 90 minutes or less?

Keep it simple, stupid! Keeping your mission relatively straight forwards and easy to understand is a great way to start out with mission making.

Best of luck with creating your mission! If you have any questions, remember that we're all one team- ask for help from other members or staff. :)