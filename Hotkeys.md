# Hotkeys list

## Improvements when copying blocks/entities

To copy something you need to look at it and it has to be in the range you can hit it.

Note: to copy a block you need gamemode creative.

### PickBlock (mouse middle button)

* Copies the head of the player you are looking at (the head skin comes from his username).

### Alt + PickBlock (default mouse middle button)

A line is added in the tooltip indicating that it has BlockStateTag

* Copies the block and its BlockStateTag.  
    Note: Block states are extra pieces of data that further define a block, such as how it appears or behaves [(wiki)](https://minecraft.fandom.com/wiki/Block_states).
    
* It equips you with leather armor with a color based on the average color from the player's skin.
    

### Ctrl + PickBlock (mouse middle button)

A line is added in the tooltip indicating that it has BlockEntityTag / EntityTag / SkullOwner

* Copies Item Frame with item, invisibility, rotation, etc.
* Copies Armor Stand with pose, equipped items, arms, NoBasePlate, etc.
* Copies Block Entity and set the item name to the CustomName of the block (if the block has one).
* Copies the head of the player you are looking at (the head skin comes from his skin).

## General

### Ctrl +/- (Toggle GUI size)

It requires there to be an open gui to work.

Pressing it changes the GUI size to 1 and pressing it again returns it to the previous size. This can be useful if you want to see a large Imagetext.

### Ctrl + C (Copy item name)

You need to have the cursor over an item.

Copies the name of the item.

### Alt + C (Copy item name with style)

You need to have the cursor over an item.

Copies the styled (colors, bold, etc.) name of an item (JSON).