---
title: "Cull Detachment Zuggle"
uid: "R14"
draft: true
label: "CDTZ"
versions: ["1.0.0", "1.1.0", "1.1.1", "1.1.2", "1.2.0", "1.2.1", "1.3.0/1.4.0", "1.4.1", "1.4.2", "1.4.3", "Switch 2"]
credits: ["mulberry"]
date: "2026-07-11"
description: "Cull Detachment allows precise control of unculling Link in the menu, enabling load zuggle methods with lenient timing."
aliases: []
tags: ["culling", "zuggling"]
---

# Cull Detachment Zuggle

## Summary

By giving us a way to uncull Link at a precise time in the pause screen, Cull Detachment and Swap Resync allow easy zuggling of any equipment. The pause buffer timing windows range from lenient to infinite, at the cost of some setup. This method is a convenient way to [zuggle Master Swords](uid:5RG), zuggle equipment and fusable items exclusive to minigames, and zuggle any weapon on version `1.1.2`.

The zuggle can also degrade into an SLD on some pause buffer timings.

!!!note "Zuggling without loading?"
	The methods listed here complete the zuggle by loading a different file. While it's theoretically possible to complete it with a fail drop instead, as with most zuggle setups, this has not been fully explored yet.

_Discovered by mulberry - July 11th, 2026_

## Cull Source Variants

The cull source for Link is almost always an SDC stick, but what you put in the culling area depends on your goals and version. The SDC itself needs to be in the culling area if you want to zuggle out of the Prologue or minigames, and a Fuse Entangle parent also has to be there on version `1.2.0` or later. If you need to add both, you can full-fuse the SDC to some equipment instead.

## General Method

The exact steps will vary depending on the setup used, and SLD may limit which save files you can reload into, but the gist of every variant is this:

- Equip the item to zuggle, and the FE parent of the Trigger item
- Cull Link using the glued SDC
- If aiming to zuggle a Decayed or regular Master Sword, swap to some other (droppable) weapon, unpause, pause again
- Drop unrelated equipment to create buffer timing
	- For most players, 7 will be enough to create a lenient timing window
	- Players on the Switch 2 Edition should consider doubling that, since equipment drops twice as fast
	- You can drop up to 18 buffers without hitting the drop limit of 21, which should give you plenty of time
	- If your cull detachment setup doesn't depend on any unprotected dropped equipment, you don't even need to stop there
- Drop the zuggle target (or desynced weapon) and swap to something else of the same kind
- Pause buffer
- Unequip Trigger parent to uncull the SDC and Link
- Re-equip the Trigger parent to resync
- Drop the swapped-to equipment
- Reload another file without unpausing
- The target equipment will either be on Link's back/hand (load zuggle), or will have dropped in the new file at the same co-ordinates (SLD)

## Zuggle or SLD?

Getting the zuggle is ideal, but the SLD transfer method exists as a backup approach. Which transfer method you end up using will vary depending on a number of factors:

- Your game version
- If you put the SDC stick (or just its parent) in the culling area
- If you're zuggling a Decayed or regular Master Sword
- How you time your final pause, relative to the target's **zuggle drop frame**

The zuggle drop frame is the frame where the game has decided that the drop-queued target is allowed to drop off Link, but before the drop actually starts. This frame is usually the one that leads to successful SLD, but results can vary:

<div class="opt-explicit-blocks">
<table>
	<thead>Equipment transfer result</thead>
	<tr>
		<th rowspan="2">Game version, Target equipment</th>
		<th colspan="4">Timing of final <kbd>+</kbd> press vs zuggle drop frame</th>
	</tr>
	<tr>
		<th>Before</th>
		<th>Exactly on</th>
		<th>1 frame after</th>
		<th>2+ frames after</th>
	</tr>
	<tbody>
		<tr><th><code>1.0.0</code>–<code>1.1.2</code> (Master Sword)</th>
			<td rowspan="5" class="result-success">✅ Load Zuggle</td>
			<td colspan="3" class="result-failure">❌ Deleted</td>
		</tr>
		<tr><th><code>1.0.0</code>–<code>1.1.1</code> (other)</th>
			<td colspan="2" class="result-proceed">⚠️ SLD</td>
			<td class="result-failure">❌ Deleted</td>
		</tr>
		<tr><th><code>1.1.2</code> (other)</th>
			<td class="result-proceed">⚠️ SLD</td>
			<td colspan="2" class="result-failure">❌ Deleted</td>
		</tr>
		<tr><th><code>1.2.0</code>+ (Master Sword)</th>
			<td colspan="3" class="result-failure">❌ Deleted</td>
		</tr>
		<tr><th><code>1.2.0</code>+ (other)</th>
			<td colspan="3" class="result-proceed">⚠️ SLD (provided the SDC is also in the culling area)</td>
		</tr>
	</tbody>
</table>
</div>

The 'Master Sword' equipment subcategory applies if you are zuggling a regular or Decayed Master Sword. The additional steps needed to successfully unzuggle a Master Sword are documented in Master Sword Liberation.

### Post-SLD Retrieval

If you transfer with SLD, you will have to retrieve it before going through another loading screen, so you will need to load directly into a file where the target's drop point:

- is inbounds in the new map
- is close by, if in the overworld

Load Zuggle is guaranteed to transfer no matter what you select, so any file will work. You can even return to the title screen (e.g. to switch between files on Switch 2 Edition) and still zuggle successfully.

