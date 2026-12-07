---
title: "Super Fuse Overload"
uid: "TX4"
label: "SFO"
versions: ["1.0.0", "1.1.0", "1.1.1", "1.1.2", "1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
credits: ["Aergyl", "Jordan", "MandelbrotChaylay", "mulberry", "Squidwest"]
date: "2025-12-06"
description: "By creating 600-700 Cold Fuse connections, the game can be prevented from forming any new dependencies. Mainly used to obtain Mineru's Arm and Zelda's Torch."
aliases: ["super-fuse-overload"]
tags: ["weapon", "overload", "fuse", "mineru"]
---

# Super Fuse Overload

## Summary

By creating 600-700 dependencies via Fuse, the game will be overloaded and unable to form any new dependencies. This causes every actor to act [Zuggle Overloaded](uid:8QH), and every equipment to act [Fuse Overloaded](uid:76A).

_Discovered by mulberry, Aergyl; Optimizations by Aergyl, Jordan, MandelbrotChaylay, mulberry, Squidwest_

### Technical Info ?
---
notoc: true
---

When the game needs one actor to update later than another, it creates a "dependency", which enforces this order. This is used frequently when two objects need to interact outside of physics collisions, such as:

- user->equipment
- equipment->fuse
- mountable->rider
- liftable->lifter
- And so on.

Each actor stores every dependency it's a part of, with a limit of 33 dependencies per actor (29 on `1.0.0`). If a dependency tries to be created, but one or both actors have a full array, the dependency will simply not form. This is the cause of Zuggle Overload and Fuse Overload, among others.

However, the game itself also stores _all_ existing dependencies in a "global array" with a maximum of 750 entries. If this array is filled, dependencies will _always_ fail to be created, even if there is room in the involved actors' own arrays. This is the mechanism Super Fuse Overload exploits.

## Preface

- SFO is a complex glitch no matter how it's performed. It is highly recommended that you familiarize yourself with the component glitches of your chosen method before beginning.
- Many applications of SFO need special adjustments to the basic methods provided on this page. For clarity, these have been split off into their own pages.
- When near or at SFO, the game will perform a Panic Blood Moon in an attempt to clear the overload. Many game states can prevent these, so SFO is generally paired with one of them:
	- Being in an event that prevents warping or saving, such as a minigame or the final boss sequence
	- Being in a Shrine of Light
	- Being in the prologue
- Lastly, SFO is also an unstable state to be in; many things can cause the game to crash should they load without a critical dependency. Known or suspected examples include:
	- A Monster-Control Crew Leader's banner
	- A Device Dispenser
	- Certain (or all) Gorons
	- A Like Like and a piece of equipment it has eaten

## Instructions

- The methods here have been divided into two categories: Local and Persistent.
	- Local methods will be deleted on warp, load, or excessive distance. This makes them unsuitable for certain things (such as Zelda's Torch), but they are usually faster and simpler than Peristent methods.
	- Persistent methods on the other hand are typically only undone by closing the game. In theory, they can be used for any application, but their increased complexity can make this suboptimal for simple needs.
- Due to their complexity, most methods have been supplied with increased-detail variants, attempting to explain the steps much more thoroughly than standard. These are seperated from the standard variants by tabbing.

=== "Local" ###

	=== "Batch->Normal DI" ####
		---
		versions: ["1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
		---

		- Likely the fastest method on this page for versions `1.2.0+`. It's also possible on earlier versions, but the need for an external culling source erases most or all of the benefits. The necessary adjustments are omitted for clarity.
		- Technically this method is meant to call for torch culling. But an external culling source is not needed, and quite frankly barely helps.
		- If you really want to make the batch DI faster, Slotted SDC Pyroculling is probably the best option.

		##### Gist ?
		---
		notoc: true
		---

		1. Use overload and a DI Ghost (`A1`) to create a batch of DI Ghost Weapons (`C`) that all share the same parent (`A3`)
		2. Place all `C` in purgatory so that they can be "equipped" all at once via `A3`
		3. Use `C` and a set of normal weapons (`D`) to create a set of DI Ghosts (`E`)

		##### Requirements
		---
		notoc: true
		---

		- 13 Zuggle Overload
		- A DI Ghost Weapon (`A1`)
		- A DI Ghost Shield (`B1`)
		- A second DI Ghost weapon will greatly simplify duplication

		##### Steps
		---
		notoc: true
		---

		=== "Condensed" ######

			1. `A1` and weapon `A2` make DI Ghost shield `A3`
			2. `B1` Overload FE shield `B2`; leave `B1` Zuggle Dropped
			3. `A2`, `A3`, and `B2` Batch DI 30 weapons `C1-C30`
			4. Distance despawn `B2` and `A2`, and fuse-over detangle `A3` from `A1`
			5. Throw purgatorize `C1-C30`
			6. Zuggle Drop `A3` to attach `C1-C30`
			7. Dupe weapons (`D1-D[n]`) off `A1` and use them to Ghost DI random materials/equipment (`E1-E[n]`) until SFO occurs
			8. Equip one more weapon and fuse something to it, but let it fully despawn. This will clear any potential Reference FE connections, averting the possibility of a game crash
			9. Pick up and drop `A3` to undo its zuggle drop

		=== "Verbose" ######

			1. `A1` and weapon `A2` make DI Ghost shield `A3`:
				1. Smuggle `A1` and equip `A2`
				2. Fuse `A3` to `A2` and pause shortly after
				3. Drop `A2`, equip and unequip another weapon, then unpause
				4. Pick up and drop `A1` to undo its Zuggle Drop
			2. `B1` Overload FE shield `B2`; leave `B1` Zuggle Dropped:
				1. Smuggle `B1`, then overload drop a shield and fuse it to a weapon
				2. Fuse `B2` to that shield, then swap to another shield
				3. Drop that other shield to drop `B1`, and don't pick `B1` back up
			3. `A2`, `A3`, and `B2` Batch DI 30 weapons `C1-C30`:
				1. Place Link's back to a wall
				2. Smuggle `A3`, equip `A2`, and overload pickup `B2`
				3. Fuse a weapon `C1` to `B2` _twice_, and pause shortly after
				4. Drop `A2`, equip and unequip another weapon, then unpause
				5. `A2` will be returned to Link's hand automatically, so repeat steps 3c-3d until the target `C[n]` refuses to DI (it falls to the ground after the second fuse instead of being ghosted)
				6. Do not drop-swap-unequip `A2`. Instead, pick up this last `C[n]` to safely delete it
			4. Distance despawn `B2` and `A2`, and fuse-over detangle `A3` from `A1`:
				1. Send `B2` and `A2` away on a rocket, checking with recall to see that they vanished when the rocket expired
				2. Smuggle `A1` and equip a random weapon
				3. Fuse something to that weapon and let it despawn
				4. Drop that weapon, then pick up and drop `A1`
			5. Throw purgatorize `C1-C32`:
				1. Smuggle `C1`, then pick up `C2`
				2. Throw `C2` to purgatorize `C1`, then unsheathe `C2` to return it to Link's hand
				3. Repeat steps 5a-5b, smuggling each `C[n]` in turn and throwing the next, until all 30 are in purgatory (equip and throw a random weapon for `C30`)
			6. Zuggle Drop `A3` to attach `C1-C32`:
				1. Smuggle `A3`
				2. Equip another shield, unpause (to let it become visibly equipped), and drop that shield
				3. Don't pick `A3` back up
			7. Dupe weapons (`D1-D[n]`) off `A1` and use them to Ghost DI random materials/equipment (`E1-E[n]`) until SFO occurs:
				1. Equip `D1`
				2. Fuse `E1` to `D1` and pause shortly after
				3. Drop `D1` and equip `D2`, then unpause
				4. Fuse `E2` to `D2` and pause shortly after
				5. Repeat 7c-7d, duping more weapons as needed, until the target `E[n]` falls through the ground instead of becoming fused. There will likely be other signs of SFO at the same time.
			8. Equip one more weapon and fuse something to it, but let it fully despawn. This will clear any potential Reference FE connections, averting the possibility of a game crash
			9. Pick up and drop `A3` to undo its zuggle drop

	=== "Overload CF" ####
		---
		versions: ["1.0.0", "1.1.0", "1.1.1", "1.1.2", "1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
		---

		- The only method on this page that can be performed without significant preparation on `1.0.0-1.1.2`, and thus the fastest method on those versions as well.

		##### Gist ?
		---
		notoc: true
		---

		1. Use overload to to create a set of shields, each cold-fused to the same weapon
		2. Cold Fuse a set of materials to every shield one-by-one

		##### Requirements
		---
		notoc: true
		---

		- 13 Zuggle Overload (9 on `1.0.0`)
		- Some of each equipment type
		- 25+ materials

		##### Steps
		---
		notoc: true
		---

		1. Overload Drop a weapon (`A`) and fuse it to a shield (`B`)
		2. Drop `B`, then duplicate 26 shields (`C1-C26`) using Overload (up to 20 of these may be dropped on the ground during this step, just be careful not to despawn `B`)
		3. Pick up B and Overload Cold Fuse `C1-C26` to `A`
		4. Faildrop `A` and drop `B`
		5. Overload Pickup `C1`
		6. Hold and drop 5 materials (`D1-D5`), Cold Fuse them to `C1`, then repeat until there are 25 materials (`D1-D25`) on the ground
		7. Faildrop `C1` and drop it aside
		8. Repeat steps 7-9 with each `C[n]`, using the same `D1-D25`
		9. After every other repetition, fuse pairs of `C[n]` together to keep under the drop limit
		10. Sometime during `C25` or `C26`, Link will begin Overload Dropping equipment inside the pause menu. _When you see this, move to step 13._
		11. Cold Fuse a random material to the current `C`. If it works correctly, collect the material and Cold Fuse the next `D[n]`, then repeat step 13. _If it fails, move to step 14._
		12. Unequip bow to free a dependency slot, then faildrop `C[n]` and drop it aside
		13. Drop `A`

=== "Persistent" ###

	=== "Nested Batch DI" ####
		---
		versions: ["1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
		---

		- The only persistent method on this page that can be reversed without closing the game.
		- Like all 1.2.0+ methods on this page, this one is technically performable on `1.0.0-1.1.2`, but the required adjustments mostly erase the upsides of the method.

		##### Gist ?
		---
		notoc: true
		---

		1. Use overload and a DI Ghost (`A`) to create a batch of DI Ghost items (`D`) that all share the same parent (`C`)
		2. Place all `D` in purgatory so that they can be "equipped" all at once via `C`
		3. Use overload and `D` to create a second batch of DI Ghost items (`E`), so that each `E` has a dependency to each `D`
		4. Recall Lock any non-DI items used in the setup

		##### Requirements
		---
		notoc: true
		---

		- 13 Zuggle Overload
		- A DI Ghost Weapon `A1`
		- A DI Ghost Shield `A2`
		- A second DI Ghost Weapon and Shield (for duping)
		- Ideally, a bow and an arrow (to manipulate overload and check for SFO)
		
		##### Steps
		---
		notoc: true
		---

		=== "Condensed" ######
	
			1. `A1` Overload FE shield `B` and Recall Lock it
			2. `A2` and `B` Ghost DI weapon `C`
			3. `A2` Overload FE weapon `D1`; leave `A2` Zuggle Dropped
			4. Equip `B`, Smuggle `C`, and Overload Pickup `D1`
			5. `B`, `C`, and `D1` Overload Batch DI 25 weapons `E1-E25`
			6. Drop `D1` (don't bother faildropping), then pick up and drop `C` to undo its Zuggle Drop
			7. `A2` Overload FE weapon `D2`; leave `A2` Zuggle Dropped
			8. Throw purgatorize `E1-E25`
			9. Equip `B` and Overload Pickup `D2`
			10. `B`, `E1-E25`, and `D2` Overload Batch DI 24 shields `F1-F24`
			11. Leave `B` dropped, then faildrop `D2` and drop it once it returns, and finally pick up and drop `A2` to undo its Zuggle Drop
			12. If desired, check for "full" SFO: Use the D-Pad to equip an unfused weapon and shield, then try to nock an arrow. If it appears, but does not attach to Link's hand, full SFO is reached
			13. Before leaving, either Recall Lock `D2`, or else simply glue it to `B`, to prevent it falling out of bounds
			14. To reverse SFO later, pick up and unequip each `F[n]` to delete 624 of the dependencies

		=== "Expanded" ######
	
			1. `A1` Overload FE shield `B` and Recall Lock it
			2. `A2` and `B` Ghost DI weapon `C`
			3. `A2` Overload FE weapon `D1`; leave `A2` Zuggle Dropped
			4. Equip `B`, Smuggle `C`, and Overload Pickup `D1`
			5. `B`, `C`, and `D1` Overload Batch DI 25 weapons `E1-E25`:
				1. Fuse `E[n]` to weapons twice and pause 2-7 frames after the second Fuse input
				2. Drop-swap-unequip `B` to DI `E[n]`; can use faildrop-swap-unequip to not have to pick up `B` every cycle
				3. Pick up `B` (if needed) and repeat 5a-5b with the next `E[n]`
			6. Drop `D1` (don't bother faildropping), then pick up and drop `C` to undo its Zuggle Drop
			7. `A2` Overload FE weapon `D2`; leave `A2` Zuggle Dropped
			8. Throw purgatorize `E1-E25`:
				1. Smuggle `E1`
				2. Pick up E2 and throw it
				3. Unsheathe E2 to return it to hand
				4. Repeat 8a-8c with each E, using any random weapon for the last throw
				5. If there are fewer than 25 weapons, don't worry about it
			9. Equip `B` and Overload Pickup `D2`
			10. `B`, `E1-E25`, and `D2` Overload Batch DI 24 shields `F1-F24`:
				1. Fuse `F[n]` to weapons twice and pause 2-7 frames after the second Fuse input
				2. Starting with `F2`, the second Fuse input will cause a strong lag spike, so pausing with the D-Pad is easier
				3. Drop-swap-unequip `B` to DI `F[n]`; _faildrop is not advised_ due to the risk of dropping the D-Pad input
				4. Pick up `B` and repeat 10a-10c with the next `F[n]`
				5. If there were more/fewer than 25 weapons in Step 9, fewer/more shields may be needed to compensate
				6. For the last few fuses, check on Menu Link after each DI. When he starts looking folded, SFO is likely complete
			11. Leave `B` dropped, then faildrop `D2` and drop it once it returns, and finally pick up and drop `A2` to undo its Zuggle Drop
			12. If desired, check for "full" SFO: Use the D-Pad to equip an unfused weapon and shield, then try to nock an arrow. If it appears, but does not attach to Link's hand, full SFO is reached
			13. Before leaving, either Recall Lock `D2`, or else simply glue it to `B`, to prevent it falling out of bounds
			14. To reverse SFO later, pick up and unequip each `F[n]` to delete 624 of the dependencies

		=== "Verbose" ######

			1. `A1` Overload FE shield `B` and Recall Lock it:
				1. Smuggle `A1`
				2. Overload Drop a weapon and fuse it to a shield
				3. Fuse `B` to weapons just once
				4. Swap weapon to resync, then drop it
				5. Pick up and drop `A1` to remove its Zuggle Drop
				6. Position `B` where desired, Recall it, and load a save while Recall is active
			2. `A2` and `B` Ghost DI weapon `C`:
				1. Smuggle `A2` and equip `B`
				2. Fuse `C` to shields and pause a few frames later
				3. Drop-swap-unequip `B` to DI `C`
			3. `A2` Overload FE weapon `D1`; leave `A2` Zuggle Dropped:
				1. Smuggle `A2`
				2. Overload Drop a shield and fuse it to a weapon
				3. Fuse `D1` to shields just once
				4. Swap shield to resync, then drop it
			4. Equip `B`, Smuggle `C`, and Overload Pickup `D1`:
				1. Ensure neither a weapon nor a shield are equipped
				2. Pick up `B` and `C`
				3. Drop-swap-unequip `C` to smuggle it
				4. Nock an arrow and pick up `D1`
			5. `B`, `C`, and `D1` Overload Batch DI 25 weapons `E1-E25`:
				1. Fuse `E[n]` to weapons twice and pause 2-7 frames after the second Fuse input
				2. Drop-swap-unequip `B` to DI `E[n]`; can use faildrop-swap-unequip to not have to pick up `B` every cycle
				3. Pick up `B` (if needed) and repeat 5a-5b with the next `E[n]`
			6. Drop `D1` (don't bother faildropping), then pick up and drop `C` to undo its Zuggle Drop
			7. `A2` Overload FE weapon `D2`; leave `A2` Zuggle Dropped:
				1. Smuggle `A2`
				2. Overload Drop a shield and fuse it to a weapon
				3. Fuse `D2` to shields just once
				4. Swap shield to resync, then drop it
			8. Throw purgatorize `E1-E25`:
				1. Smuggle `E1`
				2. Pick up E2 and throw it
				3. Unsheathe E2 to return it to hand
				4. Repeat 8a-8c with each E, using any random weapon for the last throw
				5. If there are fewer than 25 weapons, don't worry about it as long as there are at least 20
			9. Equip `B` and Overload Pickup `D2`:
				1. Ensure neither a weapon nor a shield are equipped
				2. Pick up `B`
				3. Nock an arrow, drop-swap bow, and pick up `D2` before the dropped bow unculls
			10. `B`, `E1-E25`, and `D2` Overload Batch DI 24 shields `F1-F24`:
				1. Fuse `F[n]` to weapons twice and pause 2-7 frames after the second Fuse input
				2. Starting with `F2`, the second Fuse input will cause a strong lag spike, so pausing with the D-Pad is easier
				3. Drop-swap-unequip `B` to DI `F[n]`; _faildrop is not advised_ due to the risk of dropping the D-Pad input
				4. Pick up `B` and repeat 10a-10c with the next `F[n]`
				5. If there were more/fewer than 25 weapons in Step 9, fewer/more shields may be needed to compensate
				6. For the last few fuses, check on Menu Link after each DI. When he starts looking folded, SFO is likely complete
			11. Leave `B` dropped, then faildrop `D2` and drop it once it returns, and finally pick up and drop `A2` to undo its Zuggle Drop
			12. If desired, check for "full" SFO: Use the D-Pad to equip an unfused weapon and shield, then try to nock an arrow. If it appears, but does not attach to Link's hand, full SFO is reached
			13. Before leaving, either Recall Lock `D2`, or else simply glue it to `B`, to prevent it falling out of bounds
			14. To reverse SFO later, pick up and unequip each `F[n]` to delete 624 of the dependencies

	=== "Batch->Normal DI->Detangle" ####
		---
		versions: ["1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
		---

		- Most likely the fastest persistent method on this page.
		- Technically this method is meant to call for torch culling. But an external culling source is not needed on `1.2.0+`, and quite frankly barely helps.
		- If you want to make the batch DI faster, or are on `1.0.0-1.1.2` (and thus need said external culling), Slotted SDC Pyroculling is probably the best option.

		##### Gist ?
		---
		notoc: true
		---

		1. Use overload and a DI Ghost (`A1`) to create a batch of DI Ghost Weapons (`C`) that all share the same parent (`A3`)
		2. Place all `C` in purgatory so that they can be "equipped" all at once via `A3`
		3. Use `C` and a set of normal weapons (`D`) to create DI Ghost Hover Stones (`E`) in Ihen-A Shrine
		4. Throw each `D` to detangle each `E`, leaving only the dependencies between each `C` and each `E`
		5. Create & detangle another `E` to make up for the dependencies lost in step 4

		##### Requirements
		---
		notoc: true
		---

		- 13 Zuggle Overload
		- A DI Ghost Weapon (`A1`)
		- A DI Ghost Shield (`B1`)
		- A second DI Ghost weapon will simplify duplication
		- At least 21 Hover Stones

		##### Steps
		---
		notoc: true
		---

		=== "Condensed" ######

			1. `A1` and weapon `A2` make DI Ghost shield `A3`
			2. `B1` Overload FE shield `B2`; leave `B1` Zuggle Dropped
			3. `A2`, `A3`, and `B2` Batch DI 30 weapons `C1-C30`
			4. Distance despawn `B2` and `A2`, and fuse-over detangle `A3` from `A1`
			5. Throw purgatorize `C1-C32`
			6. If desired, `A1` and `A3` may at this point be zuggled and taken into Ihen-A Shrine (aka "Midair Perch"), where a limitless supply of Hover Stones is present
			7. Zuggle Drop `A3` to attach `C1-C32`
			8. Dupe weapons (`D1-D[n]`) off `A1` and use them to Ghost DI Hover Stones (`E1-E[n]`) until SFO occurs
			9. Throw each `D[n]` to detangle the Hover Stones
			10. Repeat steps 7-8 with one more `D[n]` and `E[n]` to make up for the detangled dependencies
			11. Equip one more weapon and fuse something to it, but let it fully despawn. This will clear any potential Reference FE connections, averting the possibility of a game crash
			12. Pick up and drop `A3` to undo its zuggle drop

		=== "Verbose" ######

			1. `A1` and weapon `A2` make DI Ghost shield `A3`:
				1. Smuggle `A1` and equip `A2`
				2. Fuse `A3` to `A2` and pause shortly after
				3. Drop `A2`, equip and unequip another weapon, then unpause
				4. Pick up and drop `A1` to undo its Zuggle Drop
			2. `B1` Overload FE shield `B2`; leave `B1` Zuggle Dropped:
				1. Smuggle `B1`, then overload drop a shield and fuse it to a weapon
				2. Fuse `B2` to that shield, then swap to another shield
				3. Drop that other shield to drop `B1`, and don't pick `B1` back up
			3. `A2`, `A3`, and `B2` Batch DI 30 weapons `C1-C30`:
				1. Place Link's back to a wall
				2. Smuggle `A3`, equip `A2`, and overload pickup `B2`
				3. Fuse a weapon `C1` to `B2` _twice_, and pause shortly after
				4. Drop `A2`, equip and unequip another weapon, then unpause
				5. `A2` will be returned to Link's hand automatically, so repeat steps 3c-3d until the target `C[n]` refuses to DI (it falls to the ground after the second fuse instead of being ghosted)
				6. Do not drop-swap-unequip `A2`. Instead, pick up this last `C[n]` to safely delete it
			4. Distance despawn `B2` and `A2`, and fuse-over detangle `A3` from `A1`:
				1. Send `B2` and `A2` away on a rocket, checking with recall to see that they vanished when the rocket expired
				2. Smuggle `A1` and equip a random weapon
				3. Fuse something to that weapon and let it despawn
				4. Drop that weapon, then pick up and drop `A1`
			5. Throw purgatorize `C1-C32`:
				1. Smuggle `C1`, then pick up `C2`
				2. Throw `C2` to purgatorize `C1`, then unsheathe `C2` to return it to Link's hand
				3. Repeat steps 5a-5b, smuggling each `C[n]` in turn and throwing the next, until all 30 are in purgatory (equip and throw a random weapon for `C30`)
			6. If desired, `A1` and `A3` may at this point be zuggled and taken into Ihen-A Shrine (aka "Midair Perch"), where a limitless supply of Hover Stones is present
			7. Zuggle Drop `A3` to attach `C1-C32`:
				1. Smuggle `A3`
				2. Equip another shield, unpause (to let it become visibly equipped), and drop that shield
				3. Don't pick `A3` back up
			8. Dupe weapons (`D1-D[n]`) off `A1` and use them to Ghost DI Hover Stones (`E1-E[n]`) until SFO occurs:
				1. Equip `D1`
				2. Fuse `E1` to `D1` and pause shortly after
				3. Drop `D1` and equip `D2`, then unpause
				4. Fuse `E2` to `D2` and pause shortly after
				5. Repeat 7c-7d, duping more weapons as needed, until the target `E[n]` falls through the ground instead of becoming fused. There will likely be other signs of SFO at the same time.
			9. Throw each `D[n]` to detangle the Hover Stones
			10. Repeat steps 7-8 with one more `D[n]` and `E[n]` to make up for the detangled dependencies
			11. Equip one more weapon and fuse something to it, but let it fully despawn. This will clear any potential Reference FE connections, averting the possibility of a game crash
			12. Pick up and drop `A3` to undo its zuggle drop

	=== "DI Break Detanglement" ####
		---
		versions: ["1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
		---

		- More versatile than the preceding method, but typically slightly slower as well.
		- Besides the change in fuse child, and in detanglement method, the two are identical.

		##### Gist ?
		---
		notoc: true
		---

		1. Use overload and a DI Ghost (`A1`) to create a batch of DI Ghosts (`C`) that all share the same parent (`A3`)
		2. Place all `C` in purgatory so that they can be "equipped" all at once via `A3`
		3. Use `C` and a set of normal items (`D`) to create DI Ghosts of fragile fuses (`E`)
		4. Break each `D` to detangle each `E`, leaving only the dependencies between each `C` and each `E`
		5. Create & detangle a couple more `E` to make up for the dependencies lost in step 4

		##### Requirements
		---
		notoc: true
		---

		- 13 Zuggle Overload
		- A DI Ghost Weapon (`A1`)
		- A DI Ghost Shield (`B1`)
		- A second DI Ghost weapon will simplify duplication
		- At least 21 "fragile fuses" (Must not be replacement actors(link it))

		##### Steps
		---
		notoc: true
		---

		=== "Condensed" ######

			1. `A1` and weapon `A2` make DI Ghost shield `A3`
			2. `B1` Overload FE shield `B2`; leave `B1` Zuggle Dropped
			3. `A2`, `A3`, and `B2` Batch DI 30 weapons `C1-C30`
			4. Distance despawn `B2` and `A2`, and fuse-over detangle `A3` from `A1`
			5. Throw purgatorize `C1-C32`
			7. Zuggle Drop `A3` to attach `C1-C32`
			8. Dupe weapons (`D1-D[n]`) off `A1` and use them to Ghost DI the fragile fuses (`E1-E[n]`) until SFO occurs
			9. Throw each `D[n]` at bees or another enemy to Break Detangle the fuses
			10. Repeat steps 7-8 with one more `D[n]` and `E[n]` to make up for the detangled dependencies
			11. Equip one more weapon and fuse something to it, but let it fully despawn. This will clear any potential Reference FE connections, averting the possibility of a game crash
			12. Pick up and drop `A3` to undo its zuggle drop

		=== "Verbose" ######

			1. `A1` and weapon `A2` make DI Ghost shield `A3`:
				1. Smuggle `A1` and equip `A2`
				2. Fuse `A3` to `A2` and pause shortly after
				3. Drop `A2`, equip and unequip another weapon, then unpause
				4. Pick up and drop `A1` to undo its Zuggle Drop
			2. `B1` Overload FE shield `B2`; leave `B1` Zuggle Dropped:
				1. Smuggle `B1`, then overload drop a shield and fuse it to a weapon
				2. Fuse `B2` to that shield, then swap to another shield
				3. Drop that other shield to drop `B1`, and don't pick `B1` back up
			3. `A2`, `A3`, and `B2` Batch DI 30 weapons `C1-C30`:
				1. Place Link's back to a wall
				2. Smuggle `A3`, equip `A2`, and overload pickup `B2`
				3. Fuse a weapon `C1` to `B2` _twice_, and pause shortly after
				4. Drop `A2`, equip and unequip another weapon, then unpause
				5. `A2` will be returned to Link's hand automatically, so repeat steps 3c-3d until the target `C[n]` refuses to DI (it falls to the ground after the second fuse instead of being ghosted)
				6. Do not drop-swap-unequip `A2`. Instead, pick up this last `C[n]` to safely delete it
			4. Distance despawn `B2` and `A2`, and fuse-over detangle `A3` from `A1`:
				1. Send `B2` and `A2` away on a rocket, checking with recall to see that they vanished when the rocket expired
				2. Smuggle `A1` and equip a random weapon
				3. Fuse something to that weapon and let it despawn
				4. Drop that weapon, then pick up and drop `A1`
			5. Throw purgatorize `C1-C32`:
				1. Smuggle `C1`, then pick up `C2`
				2. Throw `C2` to purgatorize `C1`, then unsheathe `C2` to return it to Link's hand
				3. Repeat steps 5a-5b, smuggling each `C[n]` in turn and throwing the next, until all 30 are in purgatory (equip and throw a random weapon for `C30`)
			7. Zuggle Drop `A3` to attach `C1-C32`:
				1. Smuggle `A3`
				2. Equip another shield, unpause (to let it become visibly equipped), and drop that shield
				3. Don't pick `A3` back up
			8. Dupe weapons (`D1-D[n]`) off `A1` and use them to Ghost DI the fragile fuses (`E1-E[n]`) until SFO occurs:
				1. Equip `D1`
				2. Fuse `E1` to `D1` and pause shortly after
				3. Drop `D1` and equip `D2`, then unpause
				4. Fuse `E2` to `D2` and pause shortly after
				5. Repeat 7c-7d, duping more weapons as needed, until the target `E[n]` falls through the ground instead of becoming fused. There will likely be other signs of SFO at the same time.
			9. Throw each `D[n]` at bees or another enemy to Break Detangle the fuses
			10. Repeat steps 7-8 with one more `D[n]` and `E[n]` to make up for the detangled dependencies
			11. Equip one more weapon and fuse something to it, but let it fully despawn. This will clear any potential Reference FE connections, averting the possibility of a game crash
			12. Pick up and drop `A3` to undo its zuggle drop

	=== "Overload CF->Pcull" ####
		---
		versions: ["1.0.0", "1.1.0", "1.1.1", "1.1.2", "1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
		---

		- I don't know if this method has any unique merit left now that culling has been unlocked on early patches? But it has historical strengths, so idk...

		##### Gist ?
		---
		notoc: true
		---

		1. Use overload to to create a set of shields (`C`), each cold-fused to the same weapon (`B`), which itself is fused to a shield (`A`)
		2. Cold Fuse a second set of shields (`D`) to every (`C`), one-by-one
		3. Use some kind of culling tech to permacull `A`, every `C`, and every `D`, so that nothing can unload
		4. Ensure the culling tech does not unload

		##### Requirements
		---
		notoc: true
		---

		- 13 Zuggle Overload (9 on `1.0.0`)
		- Some kind of culling tech (Slotted SDC Pyroculling is used in the steps), with parent equipment `P`

		##### Part 1: Creating the dependencies
		---
		notoc: true
		---

		1. Drop `P` so that Link culls whenever the game is paused
		2. Overload Drop a weapon (`A1`) and fuse it to a shield (`B`)
		3. Drop `B`, then duplicate 25 shields (`D1-D25`) using overload (up to 19 of these may be dropped on the ground during this step, just be careful not to despawn `B` or `P`)
		4. Pick up `B` and Overload Cold Fuse `D1-D25` to `A1`. This will protect them against the drop limit as long as you don't pick any of them up
		5. Swap weapons to delete `A1`, then overload drop a new weapon (`A2`) and fuse it to `B`
		6. Drop `B`, then duplicate 26 shields (`C1-C26`) using overload (up to 20 of these may be dropped on the ground during this step, just be careful not to despawn `B`)
		7. Pick up `B` and **Overload Cold Fuse** `C1-C26` to `A2`
		8. **Fail-drop** `A2` and drop `B`
		9. Overload Pickup `C1`
		10. **Overload Cold Fuse** `D1-D25` to `C1`
		11. **Fail-drop** `C1` and **drop** it aside
		12. Repeat steps 8-10 with each `C[n]`, using the **same** `D1-D25` instead of duping a new set
		13. After every other repetition, fuse pairs of `C[n]` together to keep under the drop limit
		14. Sometime during `C25` or `C26` (possibly earlier in busy areas), Link will begin Overload Dropping equipment inside the pause menu. _When you see this, move to step 13._
		15. **Overload Cold Fuse** an unrelated material to `C[n]`. If it works, **Collect it** and **Overload Cold Fuse** the next `D[n]`, then repeat. If it fails, _proceed to step 12_
		16. **Fail-drop** `C[n]` and **drop** it. You may have to **unequip your bow** for it to return. **Be sure it returns before dropping it.**
		17. **Drop** `A`

		##### Part 2: Permaculling the shields
		---
		notoc: true
		---

		1. [Drop Zuggle](uid:0YL) a shield. If `E` was prepared, it can be used.
		2. Pick up one of `B`, `C[n]`, or `D[n]` and drop it. The pause culling will intervene and permacull the equipped shield
		3. Repeat steps 2 for _all_ `B`, `C[n]`, and `D[n]`, ultimately resulting in the entire setup being permaculled
		8. Make a dependency space (unequip or desync stuff until something can be correctly equipped via the D-Pad) and pick up `P` to prevent it and its child dependencies from despawning
		9. To take this SFO through saves, additionally zuggle `P` to keep it around

	=== "Pcull Only" ####
		---
		versions: ["1.0.0", "1.1.0", "1.1.1", "1.1.2", "1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
		---

		- Probably the simplest possible SFO in terms of structure.
		- But due to the very large number of items, it is very laggy compared to the other methods on this page.

		##### Gist ?
		---
		notoc: true
		---

		1. Use some kind of duplication to repeatedly duplicate fused equipment items
		2. Use some kind of culling tech to permacull these duped items, preventing them from unloading
		3. Ensure the culling tech does not unload

		##### Requirements
		---
		notoc: true
		---

		- A way to Drop Zuggle (advised: Overload)
		- A duplication method (advised: a DI Ghost)
		- A way to cull Link (advised: Slotted SDC Pyroculling (Fused SDC Type), with parent equipment `P`)

		##### Steps
		---
		notoc: true
		---

		1. Drop `P` so that Link culls whenever the game is paused
		2. Drop Zuggle a shield. It is very highly advised that this be a fused DI Ghost, as it can then also be used as an extremely rapid duplication method
		3. Duplicate fused shields until the pouch is full. If the Drop Zuggles are DI Ghosts, this is as simple as equipping a shield and spamming A
		4. Equip a fused shield, then unpause the game (to sync the equip) and pause again while Link is unculled
		5. Drop the shield and unpause. The pause culling will intervene and permacull it
		6. Repeat steps 4-5 until the duped shields are exhausted, then dupe more and continue
		7. Eventually, Link will stop being able to sync the newly-equipped shield. SFO is done.
		8. Make a dependency space (unequip or desync stuff until something can be equipped via the D-Pad) and pick up `P` to prevent it and its child dependencies from despawning
		9. To take this SFO through saves, additionally zuggle `P` to keep it around

## Notes

### General SFO properties

- The global dependency heap is full, so no new dependencies can be created.
- Every newly-loaded NPC and enemy will overload drop everything they're carrying.
- Many such overload drops will crash the game (presumably due to missing code for interacting with the world as a dropped item?).
- Every newly-loaded fused equipment item will lose its fuse in-world (not in the inventory). It will detangle for one frame and then be deleted.

### Applications

- Like how Link drops his equipment due to Zuggle Overload, enemies and even NPCs can be made to drop their equipment upon spawning. This is the only known way to obtain several pieces of equipment:
	- The instance of Zelda that appears in the prologue carries a unique torch with unique properties.
	- Mineru's construct uses unique equipment for her arm attachment points.
	- Mino of the Monster-Control Crew (Hoz's Squad) carries a modified Wooden Mop with some broken properties.
	- Each of these equipment items has unique requirements for obtaining it, so they have (or are planned to have) their own pages.
- Furthermore, some dependencies related to Link can be blocked, in some cases allowing for item duplication:
	- The "Hold Bundle" will not be able to attach its contents, allowing for multiple variants of Bundled Item Duplication
	- Likewise, the "Throw Bundle" will also drop its item, which allows for Zonai Device duplication
	- A page detailing these unique duplication methods is planned.
- SFO bypasses the "Overload SDC protection" present on `1.2.0` and up, allowing any mountable actor to be SDC'd simply by mounting.
- Depths Ghosts will despawn without having ever taken ownership of their weapons, uniquely allowing for Kinematic Weapons to be obtained on `1.0.0` without the use of an undiscovered item.
- Every attempt at fusing something will cause Fuse Overload Fuse Storage, allowing for [Fuse Overload Fuse Entanglement](uid:G8Q) without performing actual Fuse Overload.

## Resources
- [Spreadsheet link](https://docs.google.com/spreadsheets/d/1xNB1gOLZRSF9yp1mHUsS9ymogRJa1Wz8rTliTXezeRM/edit?pli=1&hl=de&gid=0#gid=0&range=293:293)
- [Video by Tahata of the Overload CF method, obtaining Mineru's Arm](https://www.youtube.com/watch?v=R9azQV9lwJk)

??? quote "Discord References"

	- [Original Discovery](https://discord.com/channels/1086729144307564648/1110956205624532993/1446913364268683395)
	- [Original Zelda's Torch Get](https://discord.com/channels/1086729144307564648/1110956205624532993/1447220634987003984)
	- [Original Mineru's Arm Get](https://discord.com/channels/1086729144307564648/1110956205624532993/1447304812197838930)
	- [SFO Throw Duplication](https://discord.com/channels/1086729144307564648/1110956205624532993/1446921416875446423)
	- [Original DI Method](https://discord.com/channels/1086729144307564648/1109838351596527726/1467646671142916238)
	- [Optimized Hand Purg + BDI Method](https://discord.com/channels/1111875355758837830/1128775917376897145/1475776267910516747) (not the first nor the best, but the one I have a source for 👍)
	- [Hand Purg + DI Method](https://discord.com/channels/1111875355758837830/1128775917376897145/1475872486359830538)
	- [SFOFE](https://discord.com/channels/1111875355758837830/1128775917376897145/1475878511720923380)
	- [Easier Mineru's Arm Route](https://discord.com/channels/1086729144307564648/1113557914444111873/1484238374909902868)
	- [SFO BID](https://discord.com/channels/1086729144307564648/1113557914444111873/1487214470131486862)
	- [SFO KW](https://discord.com/channels/1086729144307564648/1105598687167664239/1497841862579327147)

## Related
- [Zuggle Overload](search:Zuggle Overload)
- [Despawn Interrupt](search:Despawn Interrupt)
- [Fuse Entanglement](search:Fuse Entanglement)
