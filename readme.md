Mstree's 'Rock You Like a Hurricane' addon
==========================================

![Hurricane](/readme-assets/hurricane.png)

A World of Warcraft UI Addon for Druids and those that love them.

Originally played a riff from The Scorpions' "Rock You Like a Hurricane" when a party or raid member began channeling the druid spell Hurricane.

> I laughed, I cried, this add-on became a part of me \- *Skree, Reforged Hunter*

Based on Shrugal's [ATeam Addon](http://wow.curse.com/downloads/wow-addons/details/ateam.aspx)

Retail compatibility history
----------------------------

RockU v0.1 was written for Retail WoW 4.0.1 (`##Interface: 40000`). Legion removed the spell that triggers the sound, and later patches broke the original detection code. The original addon is preserved at the [`v0.1-wow-4.0.1` tag](https://github.com/ronbo/Mstree-s--Rock-You-Like-a-Hurricane--Addon/tree/v0.1-wow-4.0.1).

| Retail patch | What changed and how it affected RockU |
| --- | --- |
| **4.0.1 (Cataclysm)** | `UNIT_SPELLCAST_CHANNEL_START` gained a `spellID` argument. RockU used `16914` to look up Hurricane's localized name with `GetSpellInfo`, then compared that name with the event's second argument. The code read the third argument as spell rank but never used it. [Channel-start event history](https://warcraft.wiki.gg/wiki/Event:UNIT_SPELLCAST_CHANNEL_START) |
| **7.0.3 (Legion pre-patch)** | Blizzard removed Hurricane as a druid spell in Retail. This was the patch that stopped party or raid casts of Hurricane from triggering the riff. Hurricane remains available in some Classic clients. [Hurricane patch history](https://warcraft.wiki.gg/wiki/Hurricane) |
| **8.0.1 (Battle for Azeroth pre-patch)** | The event dropped the spell name and rank. Its first three arguments became the unit token, cast GUID, and numeric spell ID. RockU would read the cast GUID as the spell name and the spell ID as the unused rank, so the name comparison could no longer identify the spell. [Channel-start event history](https://warcraft.wiki.gg/wiki/Event:UNIT_SPELLCAST_CHANNEL_START) |
| **11.0.0–11.0.2 (The War Within)** | Patch 11.0.0 deprecated the global `GetSpellInfo` in favor of `C_Spell.GetSpellInfo`, which returns a table. Patch 11.0.2 removed the compatibility fallback. If the original handler reaches that lookup, calling the missing global raises a Lua error. [GetSpellInfo deprecation history](https://warcraft.wiki.gg/wiki/API:GetSpellInfo) |
| **12.0.0 (Midnight pre-patch)** | The event gained a fourth argument, `castBarID`. Midnight also restricts access to cast data such as `spellID` in some contexts, so addons can only compare the ID directly when the client exposes it as an ordinary value. [Channel-start event reference](https://warcraft.wiki.gg/wiki/Event:UNIT_SPELLCAST_CHANNEL_START) · [Secret value restrictions](https://warcraft.wiki.gg/wiki/Secret_value) |

RockU filters the event's unit token with `UnitInParty(unit)`. The API documents that check as covering party and raid members. Its behavior for the player and special group types should be verified on the target client. The patch history above identifies the spell and cast API changes that broke the original trigger. [Original handler](RockU.lua#L9-L18) · [UnitInParty reference](https://warcraft.wiki.gg/wiki/API:UnitInParty)

Original installation instructions (Retail 4.0.1)
------------------------------------------------
1. Download the zip [github](https://github.com/ronbo/Mstree-s--Rock-You-Like-a-Hurricane--Addon/downloads) or [curse](http://wow.curse.com/downloads/wow-addons/details/rocku.aspx)
2. unzip
3. put RockU folder in the usual place, probably something like: 
...World of Warcraft\Interface\AddOns\

Commands
--------

Type these commands in your chat window.

###To enable:##

    /rocku enable 

###To disable:##

    /rocku disable

Links
-----

[Project Page](http://reforged.posterous.com/rock-you-like-a-hurricane-addon)

[Github Page](https://github.com/ronbo/Mstree-s--Rock-You-Like-a-Hurricane--Addon)

[Curse Page](http://wow.curse.com/downloads/wow-addons/details/rocku.aspx)

[Curseforge Page](https://wow.curseforge.com/addons/rocku/)

[Reforged Guild](http://reforged.net) \-Late-night raids on Runetotem US 
