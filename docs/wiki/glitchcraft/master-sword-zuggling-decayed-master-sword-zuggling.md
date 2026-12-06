---
title: "Master Sword Zuggling / Decayed Master Sword Zuggling"
uid: "5RG"
label: "MSZ"
versions: ["1.0.0", "1.1.0", "1.1.1", "1.1.2", "1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
credits: ["Zas", "mulberry"]
date: "2023-11-06"
description: "Allows you to zuggle the master sword or decayed master sword by desyncing it"
aliases: ["master-sword-zuggling"]
tags: ["zuggling", "desync", "weapon"]
---

# Master Sword Zuggling

## Summary
Allows you to zuggle the master sword or decayed master sword by desyncing it.

The Master Sword that Link wields in the Prologue doesn't have any special restrictions on zuggling once you have it out of its original map. See _MsgNotFound_ for strategies on performing that first heist.

_Original method discovered by Zas, optimization by mulberry - 6 November 2023_

_Cull Detachment Zuggle method discovered by mulberry - 11th July 2026_

## Instructions
=== "Method 1 (Mineru culling)"
    1. Obtain a Mineru Culled Object.
    2. Bring the Mineru Culled Object to a location where holding a Mineru Culled Object causes you to blink.
    3. Equip the master sword
    4. Hold the Mineru Culled Object and put your back to a wall.
    5. Use the map rune to pause.
    6. Switch weapons to a droppable weapon
    7. View a memory then drop the weapon
    8. Unpause and drop the Mineru Culled Object.
    9. zuggle the newly equipped weapon.

=== "Method 2 (Like Like)"
    1. FE an object
    2. Feed the item that the object is fed to to a like like and also feed it a time bomb
    3. While the like like is preparing to eat it, pickup the FE'd object and face Link's back to a wall
    4. equip MS/DMS
    5. wait until link culls
    6. pause right when the time bomb in the like like explodes
    7. equip a different weapon
    8. watch a memory
    9. drop the equiped weapon, then unpause
    10. Zuggle the newly equipped weapon.

=== "Method 3 (Cull Detachment)"

    === "Regular Master Sword"
        The [page on Cull Detachment Zuggle](uid:R14) describes the method to zuggle a Master Sword with this technique.

    === "Decayed Master Sword"
        Using Cull Detachment is the easiest way to zuggle the Decayed Master Sword on version `1.1.2` and up. It will also work on older versions if the above methods aren't working for you.

        This method assumes your target save has already taken the Decayed Master Sword from the stump in the Room of Awakening, and you need to start a new game to re-obtain it. It uses the same DI equipment constellation as zuggling the MNF Master Sword, but with different preparation and slightly different execution.

        1. Manually save at Akkala Citadel Ruins
        1. Start a new game, pick up the Decayed Master Sword as intended, and continue until you can enter one of the three starter shrines
            - If playing on the Switch 2 Edition, you can do this in an alternate file if you prefer
        1. Get an autosave inside a shrine
        1. Follow [the Cull Detachment Zuggle setup for zuggling the Prologue Master Sword](uid:056) from obtaining the DI weapon/shield, until you're ready to return to the title screen
        1. Reload the new game autosave (with or without returning to the title screen)
        1. Ensure you have a weapon equipped (and if it's the Decayed Master Sword, that it didn't overload drop and get nuked from existence; pressing <kbd>Y</kbd> should **not** make Link look confused at his right hand) and at least one free weapon slot
        1. Fill up the Weapons tab:
            - (`1.0.0`–`1.1.2`) Pick up repeated copies of the weapon at Link's feet. Once the tab is full, swap to one of them
            - (`1.2.0`+) Pick up one copy, unequip your current weapon, then repeatedly pick up the drop zuggled weapon at Link's feet until the weapons tab is full
        1. Pick up shield `S2`, and up to three more copies if you want more pause buffer leniency
            - Any equipment already picked up on GSI is equally useful for pause buffers
        1. Pause, drop the equipped weapon, and swap to the DMS
        1. Unpause and wait for Link to cull
        1. Swap to another weapon and unpause to complete the desync
        1. Pause, drop 4 of your 5 unequipped filler weapons, drop all of your unequipped shields, then drop your equipped weapon and swap to the last remaining filler weapon
        1. Pause buffer
            - You **must** pause before the buffer drops complete being processed
        1. Unequip and re-equip your shield to perform Cull Detachment and Swap Resync
        1. Drop your equipped weapon
        1. Reload your manual save

        The Decayed Master Sword will be zuggled on Link when you load back in.

## Notes
This can be combined with Master Sword Liberation to drop the dms/ms.

## Resources
- [Discord](https://discord.com/channels/1086729144307564648/1105598687167664239/1171061365667020821)
- [Altenative method (mulberry)](https://discord.com/channels/1086729144307564648/1105598687167664239/1178791475216134194)

## Related
- [Mineru Culling](search:Mineru Culling)
- [Zuggling](search:Zuggling)
