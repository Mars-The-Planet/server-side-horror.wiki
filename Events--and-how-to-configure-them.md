Here you can learn about all of the events from this mod and how their configs work. If you want to learn how to configure mods, check out [this page](https://github.com/Mars-The-Planet/Deimos/wiki/How-to-configure-mods-made-with-Deimos) where I explain how to configure my mods. 

Most events have two config options: the first to enable/disable events, and the second to set the chance of the event occurring per tick. So, for example, if the chance is set to 500 000, the event has a chance of happening 1 in 500 000 per tick, meaning 0,0002% per tick

## Herobrine Starer
Spawns a Herobrine starting at a random player. When spawning him, the mod always ensures there's a line of sight between the random player and Herobrine. When the player looks at him, he disappears. 

`herobrine_starer_chance` by default set to `120000`

`herobrine_starer_enable` by default set to `true`

## Fake Joiner
Picks a random player who has previously joined the game and fakes them joining the server. The mod sends a fake player joining message and adds the fake player to the tab. There is also a 50/50 chance for the fake joiner to send something in chat that has been said on the server previously.

`fake_joiner_chance` by default set to `720000`

`fake_joiner_enable` by default set to `true`
