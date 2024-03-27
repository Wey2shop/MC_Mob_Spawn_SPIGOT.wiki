### Charging Stations are a 3x3/4 multiblock structures
3 on the <B>X</B> axis<BR>3 on the <b>Y</b> axis<BR>4 on the <b>Z</b> axis

You can Foillow this Guide to build one. 
Picture this as a 3 dimentional structure.<BR>
![mb](https://github.com/Wey2shop/MC_Mob_Spawn_SPIGOT/assets/51450618/c8c6845b-9048-4a34-bd62-d48934907c2d)


<BR>
***>Step 1 Layer 1
<BR>
`{GRAVEL}{GRAVEL}{GRAVEL} `<BR>
`{GRAVEL}{GRAVEL}{GRAVEL}`<BR>
`{GRAVEL}{GRAVEL}{GRAVEL}`<BR><BR>
***>Step 2 Layer 2
<BR>
`{Lightning_Rod}{Lightning_Rod}{Lightning_Rod}`<BR>
`{Lightning_Rod}{Quatrz_block}{Lightning_Rod}`<BR>
`{Lightning_Rod}{Lightning_Rod}{Lightning_Rod}`<BR><BR>
***>Step 3 Layer 3
<BR>
`{Lightning_Rod}{Lightning_Rod}{Lightning_Rod}`<BR>
`{Lightning_Rod}{Quatrz_block}{Lightning_Rod}`<BR>
`{Lightning_Rod}{Lightning_Rod}{Lightning_Rod}`<BR><BR>
***>Step 4 Layer 4
<BR>
`{Daylight_detector}{Daylight_detector}{Daylight_detector}`<BR>
`{Daylight_detector}{REDSTONE_LAMP}{Daylight_detector}`<BR>
`{Daylight_detector}{Daylight_detector}{Daylight_detector}`<BR><BR>

Then you just stand on the Redstone Block whilst holding a Redstone torch in your hand and your Battery power Will begin to recharge.
<BR>



###UPDATE: <BR>
I think this image is self explanatory, Same structure Diffrent core Differnt Charge rate
![mn](https://github.com/Wey2shop/MC_Mob_Spawn_SPIGOT/assets/51450618/e60bc356-4a3f-4dca-946b-bad093b08c97)
<BR>
You Could Even Embed it in the ground.
<BR>
<LINE>
![nh](https://github.com/Wey2shop/MC_Mob_Spawn_SPIGOT/assets/51450618/8a147c36-70f5-4661-90b9-a4e21b537b5d)

<BR>


<details>
<summary>Technical Information</summary>
### In an RUA Block we run this;<BR>
`execute as @a[nbt={SelectedItem:{id:"minecraft:redstone_torch"}}] at @s if block ~ ~-1 ~ minecraft:redstone_lamp if block ~1 ~-1 ~ minecraft:daylight_detector if block ~-1 ~-1 ~ minecraft:daylight_detector if block ~ ~-1 ~1 minecraft:daylight_detector if block ~ ~-1 ~-1 minecraft:daylight_detector if block ~1 ~-1 ~ minecraft:daylight_detector if block ~1 ~-1 ~1 minecraft:daylight_detector if block ~1 ~-1 ~-1 minecraft:daylight_detector if block ~-1 ~-1 ~ minecraft:daylight_detector if block ~-1 ~-1 ~1 minecraft:daylight_detector if block ~-1 ~-1 ~-1 minecraft:daylight_detector if block ~ ~-2 ~ minecraft:quartz_block if block ~1 ~-2 ~ minecraft:lightning_rod if block ~-1 ~-2 ~ minecraft:lightning_rod if block ~ ~-2 ~1 minecraft:lightning_rod if block ~ ~-2 ~-1 minecraft:lightning_rod if block ~1 ~-2 ~ minecraft:lightning_rod if block ~1 ~-2 ~1 minecraft:lightning_rod if block ~1 ~-2 ~-1 minecraft:lightning_rod if block ~-1 ~-2 ~ minecraft:lightning_rod if block ~-1 ~-2 ~1 minecraft:lightning_rod if block ~-1 ~-2 ~-1 minecraft:lightning_rod if block ~ ~-3 ~ minecraft:quartz_block if block ~1 ~-3 ~ minecraft:lightning_rod if block ~-1 ~-3 ~ minecraft:lightning_rod if block ~ ~-3 ~1 minecraft:lightning_rod if block ~ ~-3 ~-1 minecraft:lightning_rod if block ~1 ~-3 ~ minecraft:lightning_rod if block ~1 ~-3 ~1 minecraft:lightning_rod if block ~1 ~-3 ~-1 minecraft:lightning_rod if block ~-1 ~-3 ~ minecraft:lightning_rod if block ~-1 ~-3 ~1 minecraft:lightning_rod if block ~-1 ~-3 ~-1 minecraft:lightning_rod if block ~ ~-4 ~ minecraft:gravel if block ~1 ~-4 ~ minecraft:gravel if block ~-1 ~-4 ~ minecraft:gravel if block ~ ~-4 ~1 minecraft:gravel if block ~ ~-4 ~-1 minecraft:gravel if block ~1 ~-4 ~ minecraft:gravel if block ~1 ~-4 ~1 minecraft:gravel if block ~1 ~-4 ~-1 minecraft:gravel if block ~-1 ~-4 ~ minecraft:gravel if block ~-1 ~-4 ~1 minecraft:gravel if block ~-1 ~-4 ~-1 minecraft:gravel at @s positioned ~ ~10 ~ run scoreboard players add @p BattPOW 2?`

To make life easier i made a command Generator
https://mc124.w3spaces.com/MC1.2.html
