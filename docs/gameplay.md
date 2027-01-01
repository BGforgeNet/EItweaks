## Gameplay

- [Walking and running](#walking-and-running)
- [Exploits](#exploits)
- [Genocide](#genocide)
- [PC and team](#pc-and-team)
- [Global map](#global-map)

### Walking and running

- Human (PC and NPC) run speed slightly increased to match other characters.
- Human (PC and NPC) walk speed considerably increased (it was the same as sneaking originally).
- Starter version: running depletes stamina by points rather than percentage, as the game text suggests, so a character can run longer as stamina grows: longer than before above 75 maximum stamina, shorter below it. However, higher encumbrance spends stamina faster and reduces run speed.

### Exploits

- Airy grants +2 to Sensory Magic and Trickster +2 to Use/Steal, instead of +10. This is to prevent the XP exploit with these bonuses.
- Batteries are disabled.

### Genocide

"Genocide" refers to a completionist playthrough with XP maximization.

- Reduced over-the-top armor values for golems and other "unkillable" monsters. They are now killable (albeit extremely hard). Because unkillable enemies are not very fun.
- Dragons on Gipath no longer have over 1000 hit points. Same reason.

### PC and team

- PC no longer has a level of backstab perk pre-selected. That allows for greater flexibility in character development.
- Starter version: mercenaries travel with the hero between allods and join the finale party. One from an earlier allod can be left in a later base and taken back there. `Travel=0` in `eitweaks.ini` in `mods\eitweaks` restores the original game behaviour.

### Global map

- Gipath: after the road to the witch is walked, the global map shows both the road and the witch's cave for the rest of the allod. The cave's marker travels straight to the cave, and the road's marker opens its quest screen, so the road can be entered again. Originally the road's marker led to the cave, and the road could not be entered from the map. Saves made before the change get the road back on the first visit to the village.
- Gipath: after the hero reaches the village, the global map shows the Ruins and the village apart, and the Ruins marker opens its quest screen, so the Ruins can be entered again. Originally the Ruins marker led to the village. The roads still close on the first visit. Saves made before the change get the Ruins back on the next visit to the village.
- Starter version: Gipath keeps every marker apart (`dontmergegipathzones=1` in `spelladdon.ini`), so the road and the Ruins keep the dimmer highlight of a finished zone. Saves made before the change show the Ruins finished at once and the road after the next visit to the village. The river and the islands, between the lizardmen and the orcs, also opens its quest screen once finished, where its marker led to a camp. The standalone version shows the road and the Ruins as unfinished.
- Suslanger: after the story in Death Canyon and Wormheads' Cave is over, both can be reached again from the global map, through the camp and the desert. The cave also gets a walk-out area at its entrance, and after its story the map shows it finished, as the canyon; saves made after the story show it after the next visit to the camp. Originally the way back was closed for good once the party left.
