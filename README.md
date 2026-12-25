# Text drawn by a resource pack, next to vanilla 26.4.1

![Vanilla, before and after](comparison.png)

The same 26.4.1 server, place and time of day in every picture, on Linux with lavapipe. "Before" is the nightly `0342a42`, "after" is the branch `core-text-world-26.4`. The pictures one by one are the other files here.

In the first three rows the pack is vanilla's own `core/text` with one change, `Color` to `Color.gbra` in `text.vsh`, so whatever goes through the pack changes colour. The animated text is at another moment of its cycle in each picture.

## Pixels more than 24/255 away from vanilla, in the area of each text

| | Before | After | Before, Improved Transparency | After, Improved Transparency |
|---|---|---|---|---|
| Text display | 92.6% | 0.0% | 92.6% | 0.0% |
| Underlined and struck | 28.0% | 0.1% | 28.0% | 0.1% |
| Behind glass | 88.7% | 0.0% | 68.4% | 0.0% |
| Far away | 98.8% | 0.0% | 79.2% | 0.0% |
| Name tag | 19.1% | 0.0% | 19.1% | 0.0% |

Without a pack the first scene comes out the same before and after.

## The scene of the first three rows

In a superflat world, in creative:

```
gamerule advance_time false
gamerule advance_weather false
gamerule spawn_mobs false
gamerule random_tick_speed 0
time set 12500
weather clear
fill -9 -60 9 9 -55 9 light_gray_concrete
fill -9 -60 0 9 -60 8 air
summon text_display 0.5 -56.6 6 {Tags:["demo"],text:{text:"Text display",color:"yellow"},billboard:"center",background:-16733621,transformation:{translation:[0f,0f,0f],scale:[2f,2f,2f],left_rotation:[0f,0f,0f,1f],right_rotation:[0f,0f,0f,1f]}}
summon text_display 0.5 -57.7 6 {Tags:["demo"],text:[{text:"underlined",underlined:true,color:"yellow"},{text:" and "},{text:"struck",strikethrough:true,color:"aqua"}],billboard:"center",background:-2147467209,transformation:{translation:[0f,0f,0f],scale:[1.6f,1.6f,1.6f],left_rotation:[0f,0f,0f,1f],right_rotation:[0f,0f,0f,1f]}}
summon armor_stand -3.4 -60 6.5 {Tags:["demo"],NoGravity:1b,Invulnerable:1b,CustomName:{text:"Name tag",color:"yellow"},CustomNameVisible:1b,Rotation:[180f,0f]}
summon text_display 3.6 -58.6 6.5 {Tags:["demo"],text:{text:"behind glass"},billboard:"center",background:-1716912128,transformation:{translation:[0f,0f,0f],scale:[1.4f,1.4f,1.4f],left_rotation:[0f,0f,0f,1f],right_rotation:[0f,0f,0f,1f]}}
fill 3 -60 5 3 -58 5 light_blue_stained_glass
summon text_display 0 -31 60.5 {Tags:["demo"],text:{text:"far away"},billboard:"center",background:-16733621,view_range:8f,transformation:{translation:[0f,0f,0f],scale:[14f,14f,14f],left_rotation:[0f,0f,0f,1f],right_rotation:[0f,0f,0f,1f]}}
```

The pictures are taken in spectator mode from `tp @s 0.5 -58.8 0.5 0 0`.
