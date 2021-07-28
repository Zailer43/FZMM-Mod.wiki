## Before generating any statue I recommend that you bear in mind that they can be difficult to remove
In case you place it in singleplayer you have the following options:
* `/kill @e [tag=PlayerStatue]` Kill all statues in the world
* `/kill @e [tag=PlayerStatue,distance=..3]` Kill all statues within 3 blocks
* `/data merge entity @e [tag=PlayerStatue,limit=1,sort=nearest] {Invisible:0b}` Remove the invisibility from a part of the statue so that you can remove it by hitting it (There are areas where you hit the invisible ones and cancel the blow)

If it is on a server you can:
* Check if when you grab a flint and right click you have a menu to edit armor stands, in case you do select invisibility and left click on an armor stand, then select another item from your hotbar that is not flint and hit it, repeat the process until no parts of the statue remain
* If there are plots as the last measure you can use / plot clear (Not recommended)
* Call an admin and tell him that you messed it up when placing the statue

***
## Q: I have generated a statue but I don't understand how to place it correctly
A: You must place a dispenser facing up, a hopper connected to it, place the shulker / barrel on top of the hopper and with a simple redstone mechanism or a lever activate the dispenser until it contains no armor stands

Example:

![](https://i.imgur.com/tigIB92.png)

**Note**: the mechanism can be anywhere, the statue will not come out on top of the dispenser

## Q: I have generated a statue that looks like the following:
![](https://i.imgur.com/7CbxhZU.png)

A: This is because the **dispenser must be facing up** or east

## Q: I have tried generating the statue on a server and it doesn't work
A: In case you can correctly generate the statue in singleplayer and it does not work on this server it is probably because they blocked some of the following: 
* NBT
* shulkers
* dispensers
* hoppers
* armor stands
* activate dispensers

among others, in case of being the last you can try to place the armor stands by hand manually, just remember to look to the WEST

## Q: Can I speed up the generation of skins?
A: You can do it by associating **your discord account** in [mineskin](https://mineskin.org/apikey) and entering your API Key in the mod configuration (requires Mod Menu), it must reduce between 1 and 2 seconds between each uploaded skin

## Q: Can I put a color name on my statue?
A: Yes, to format it must be with JSON (I want to improve this but for now it is like this)

## Q: Can I generate a statue without internet?
A: No, but if you have previously generated it, you can update its coordinates, address and name
***
Thanks to 42Richtofen42 for inspiring me with your two statues at Luxwander, it never would have occurred to me

Thanks to [Logstone & Jespertheend](https://statue.jespertheend.com/) for the original idea