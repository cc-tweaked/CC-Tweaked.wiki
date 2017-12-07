Pocket computers are much the same as [normal ComputerCraft](http://www.computercraft.info/wiki/Pocket_Computer) but with the ability to use upgrades beyond a normal wireless modem.

One attaches upgrades the same way as one adds an wireless modem: by crafting the upgrade above the pocket computer. Note that only one upgrade may be attached at a time.

## `pocket` library methods

### `pocket.equipBack()`
Search the player's inventory for another upgrade, replacing the existing one with that item if found. The inventory search starts from the currently selected slot, allowing one to prioritise upgrades. This will error if no such upgrade can be found.

### `pocket.unequipBack()`
This removes the pocket computer's existing upgrade. It will error if the computer currently has no upgrade.