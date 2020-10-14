# Welcome to the AlertMe wiki!

## Introduction
AlertMe is a World of Warcraft Classic addon, mainly directed to PvPers. It offers a variety of alerts (text as in chat window messages, or own scrollling text frame, sounds, progress bars
 more to come) that can be tied to various combat log events: 
* auras gained/refreshed
* auras (&spells) dispelled
* spell cast start
* spell cast success
* interrupts (with lockout info)

The sources of these events can be enemy or friendly players* around you, meaning in combat log range. On the contrary to other addons, that doesnt necessarily mean you need to have those players in target or in your party/raid. Since World of Warcraft Classic isn't giving away this information very easily, there are several mechanics in place, which will estimate missing information as good as possible. The motto here being: An incorrect alert is better than none. Incorrect meaning the duration of an enemy aura for example (the game doesn't know if an enemy has put talent points into improved XXX, unless you have the person in target).

*NPCs currently possible, but not the main focus of this addon at this point.

The addon comes with a pack of around 100 pvp relevant text-to-speech sound alerts which can of course be extended by your own sounds with LibSharedMedia.

Example screenshot of setting up alerts in the options window:
![Setup aura alerts](https://github.com/Nomar111/AlertMe/blob/master/Wiki/2020-10-14%2001_41_47-World%20of%20Warcraft.png)

Next up:
- Testing & getting release ready

Possible features in the future:
* Enemy cooldown bars/icons
* Communication of relevant combatlog info between addon users
* Icons for visualization

Shoutouts to:
- the Ace3 guys
- d87 (LibClassicDurations) for making WoW Classic playable
- the authors of LibCandyBar and LibSharedMedia
- the whole WeakAuras/wago.io team and their discord community
- StormFX for his neat little widgets
- and many more authors of great addons that have been an inspiration like: Grid2, Shadowed Unit Frames, ElvUI/TukUi, Prat, DBM, Plater,...