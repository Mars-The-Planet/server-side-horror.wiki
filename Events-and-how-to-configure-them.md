Here you can learn about all of the events from this mod and how their configs work. If you want to learn how to configure mods, check out [this page](https://github.com/Mars-The-Planet/Deimos/wiki/How-to-configure-mods-made-with-Deimos) where I explain how to configure my mods. 

Most events have two config options: the first to enable/disable events, and the second to set the chance of the event occurring per tick. So, for example, if the chance is set to 500 000, the event has a chance of happening 1 in 500 000 per tick, meaning 0,0002% per tick

### Grace Period
You can set after how many days the events described below start happening.

`grace_period` by default set to `3` -> events start happening after 3 days from starting the server

## Herobrine Starer
Spawns a Herobrine starting at a random player. When spawning him, the mod always ensures there's a line of sight between the random player and Herobrine. When the player looks at him, he disappears. 

`herobrine_starer_chance` by default set to `120000`

`herobrine_starer_enable` by default set to `true`

## Fake Joiner
Picks a random player who has previously joined the game and fakes them joining the server. The mod sends a fake player joining message and adds the fake player to the tab. There is also a 50/50 chance for the fake joiner to say something in chat that has been said on the server previously.

`fake_joiner_chance` by default set to `720000`

`fake_joiner_enable` by default set to `true`

## Random Fake Joiner
Works like the event above, but instead of pulling players and their messages from the server history, it pulls them from a list in the config file. The list consists of strings split by semicolons. The first part always dictates the fake's name, and the other parts set the possible messages.

`random_fake_joiner_chance` by default set to `720000`

`random_fake_joiner_enable` by default set to `true`

`random_fake_joiner_list` by default set to `"Projekt_M;BAF;wusup;Huh, wrong server;Hello?;I want to play with you;Want to be friends?", "IceBreak;Make a wish;No eyes always watches"`

## Jump Scare
Jump scares a random player with a face of Herobrine made from particles.

`jumpscare_chance` by default set to `1080000`

`jumpscare_enable` by default set to `true`

## Long Night
This event can start only at midnight. When it starts, the moon stops moving, and after that, there is a one in 12 000 ticks chance that the moon will start moving again. 

`long_night_chance` by default set to `75` -> the chance is one in 75 midnights

`long_night_enable` by default set to `true`

## Break and Replace Torches
Breaks or replaces torches with redstone ones.

`break_torches_chance` by default set to `720000`

`break_torches_enable` by default set to `true`

`replace_torches_chance` by default set to `720000`

`replace_torches_enable` by default set to `true`

## Random Lightning 
Players can be struck by lightning even when the sky is clear.

`random_lightning_chance` by default set to `1800000`

`random_lightning_enable` by default set to `true`

## Fake Mining and Step Noises
Plays fake mining and step noises near random players.

`fake_mining_chance` by default set to `500000`

`fake_mining_enable` by default set to `true`

`fake_steps_chance` by default set to `500000`

`fake_steps_enable` by default set to `true`

## Setting up new traps
Set up a new trap near a random player. It replaces only air blocks, so don't worry about it destroying your builds.

`setting_up_new_traps_chance` by default set to `1500000`

`setting_up_new_traps_enable` by default set to `true`

## Starting Fires
After a player wakes up, there's a chance this mod starts a fire near them.

`burn_down_house_chance_per_wake_up` by default set to `100` -> the chance is one in 100 wake ups

`burn_down_house_enable` by default set to `false`

## Joining at the build limit
When a player rejoins the server, they spawn at the build limit on a block of bedrock above the place they logged off.

`joining_on_bedrock_chance` by default set to `70` -> the chance is one in 70 rejoins

`joining_on_bedrock_enable` by default set to `true`

## Joining in an underground dungeon
Works similarly to the event above, but instead of the player rejoining on a block of bedrock, they spawn in an underground dungeon.

`joining_in_dungeon_chance` by default set to `140` -> the chance is one in 140 rejoins

`joining_in_dungeon_enable` by default set to `true`

## Removing Leaves
Removes all leaves in a random area.

`removing_leaves_chance` by default set to `2000000`

`removing_leaves_enable` by default set to `false`

## Random Signs
Places random signs near players. The text on the sign is taken from a list of possible sign tests in the config file. If you want to configure this list, you will have to have three `\n`, one for each line in the entry, and every line needs to have text, so you will need to put at least a space on every line. So the smallest possible entry looks like this: ` \n \n \n `.

`random_signs_chance` by default set to `500000`

`random_signs_enable` by default set to `true`

`random_signs_texts` by default set to: 
```
"GG\n \n \n ",
" \nBehind you\n \n ",
" \nBAF\n \n ",
" \n \n \nGG",
" \n \n \n ",
"null\n \n \n ",
"Help!\nNull is here!\nTell everyone\nabout me!",
"Leave\n \n \n:)",
"I am\nwatching\n \n ",
" \nYou shouldn’t\nbe here\n ",
"I saw what\nyou did\n \n ",
"This world\nisn’t yours\n \n ",
"You don’t\nbelong here\n \n ",
"The door\nis open\n \n ",
"It’s already\ninside\n \n ",
"I was here\n \n \n ",
"DO NOT\n \n \nFORGET",
"DO NOT\n \nRUN\n ",
" \nI can’t feel\nmy hands\n ",
"It hurts to\nbreathe\n \n ",
"Buried alive\n \n \n ",
"Still here\n \n \n ",
"EZ\n \n \n ",
"Projekt_M\nwas here\n \n ",
"I am from Mars\n \n \n "
```
## Starer
Spawns a fake player looking at a random player. When the real player looks at the fake, the fake player disappears.

`starer_chance` by default set to `420000`

`starer_enable` by default set to `true`

`starer_list` by default set to `"Projekt_M", "IceBreak", "Filios14", "Ray857", "Harlock195", "MenT97", "DanTDM"`

## Random Starer
Spawns a fake player looking in the direction of a random player. When a real player looks at the fake, the fake player disappears. The fake will have a skin and a name of a player who has previosly joined the server.

`starer_chance` by default set to `420000`

`starer_enable` by default set to `true`

## Player Heads
Spawns player heads near random players. The skin of the skull is either a skin of a player who has previously joined the server or a player from a list in the config file.

`random_heads_chance` by default set to `800000`

`random_heads_enable` by default set to `true`

`heads_from_list_chance` by default set to `800000`

`heads_from_list_enable` by default set to `true`

`heads_from_list_list` by default set to `"Projekt_M", "IceBreak", "Filios14", "Ray857", "Harlock195", "MenT97", "DanTDM"`

## Scary sounds
Plays a random sound from a list in the config file near random players.

`scary_sound_chance` by default set to `1000000`

`scary_sound_enable` by default set to `true`

`scary_sound_list` by default set to: 
```
"minecraft:block.bell.resonate",
"minecraft:block.bell.use",
"minecraft:entity.tnt.primed",
"minecraft:entity.generic.explode",
"minecraft:entity.creeper.primed",
"minecraft:entity.arrow.hit",
"minecraft:item.trident.hit_ground",
"minecraft:entity.polar_bear.ambient",
"minecraft:entity.polar_bear.ambient_baby",
"minecraft:item.crossbow.hit",
"minecraft:entity.polar_bear.death",
"minecraft:entity.polar_bear.warning",
"minecraft:entity.dragon_fireball.explode",
"minecraft:entity.splash_potion.break",
"minecraft:entity.ghast.scream",
"minecraft:entity.allay.death"
```
