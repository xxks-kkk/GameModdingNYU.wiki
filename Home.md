Welcome to the GameModdingNYU wiki!


## Week 01 Dream Bedroom

MAKE: in Hammer, make your "dream bedroom" -- it can be as decrepit or decayed or realistic as you want, just as long as it has the apparent affordances of a bedroom... what makes a bedroom seem like a bedroom?
- you must include at least 5 different prop models
- no fullbright allowed, you must have lighting and shadows

## Week 02 MAGNET

DEVELOP: (spend a few hours on this, but not like 10 hours; the goal is for you to practice working substantially, not to work yourself to death)
make a map of MAGNET (practicing 3D construction + observation + reflection on spatial experience)

in game engines, "units" rarely correspond to a coherent measuring system or scale, especially
in first person games where camera is in players' chest... so try not to measure with m / feet / units
- instead, use abstract "people" units
- use "pen / pencil" measuring technique we practiced
- measure relative to your own body, other bodies

- make a map of MAGNET
- block-out the "main circulation" using orange "measure" textures in Hammer
- ignore windows and doors... only walls / tables / counters / benches are "significant form"
- what is important for making a space "feel" like MAGNET?

- if you are using Source SDK 2013 "SourceTest", you need to copy over the 
Half-Life 2 difficulty tuning values, or else all NPCs will have 1 health and do 1 damage...
- go to SteamApps/common/Half-Life 2/hl2/cfg/ and copy:
(1) skill.cfg, (2) skill_manifest.cfg
- go to SteamApps/common/Source SDK Base 2013 Singleplayer/sourcetest/cfg/
and paste those 2 files in there

- gameplay pass / a "critical path"
- do an architectural analysis
- highlight all "cover"
- highlight all dead-ends
- first, sketch each "scene" of your level
- use only weapon_ pickups, item_ powerups, and npc_ enemies
- your entire level should use only 2 different weapon types and NPC types
- sketch your "critical path", what an ideal player would do
- number each scene according to its order on the critical path
- now, "block-out" your gameplay
- place info_nodes
- place some npc_ monsters and weapons
- give info_player_start an item_suit

NPCs have "memory", they can be fooled
what draws their "aggro"
- hear sounds, weapon impacts, humanoids will share memory
- see you